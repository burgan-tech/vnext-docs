---
sidebar_position: 2
title: HTTP Task
description: REST API calls via HTTP requests
---

# HTTP Task

HTTP Task is a task type used to send HTTP requests to external web services. With this task type, you can make calls to REST APIs, web services, and other HTTP endpoints.

## Features

- ✅ All HTTP methods are supported (GET, POST, PUT, DELETE, PATCH, etc.)
- ✅ Custom headers can be added
- ✅ Request body support (JSON, XML, etc.)
- ✅ SSL validation can be configured
- ✅ Timeout can be configured
- ✅ Response headers are captured
- ✅ Automatic JSON deserialization
- ✅ Detailed error management
- ✅ Execution duration tracking

## Task Definition

### Basic Structure

```json
{
  "key": "get-user-info",
  "flow": "sys-tasks",
  "domain": "core",
  "version": "1.0.0",
  "tags": [
    "users",
    "lookup",
    "information",
    "devices"
  ],
  "attributes": {
    "type": "6",
    "config": {
      "method": "GET",
      "url": "http://mockoon:3001/api/payments/users/{userId}",
      "headers": {
        "Content-Type": "application/json"
      },
      "timeoutSeconds": 30,
      "validateSsl": true
    }
  }
}
```

### Fields

The following fields are defined in the config section of HTTP Task. The task definition requires a `config` section.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `url` | string | - | Target URL (Required) |
| `method` | string | "GET" | HTTP method (GET, POST, PUT, DELETE, etc.) |
| `headers` | object | null | HTTP headers |
| `body` | object | null | Request body (except GET) |
| `rawBody` | string | null | Body text sent **verbatim** as UTF-8, without JSON re-serialization; takes precedence over `body`. An empty string counts as absent (falls back to `body`); `GET` sends no body. Accepted by validation since schema 0.0.62 (see "Body precedence" below) |
| `contentType` | string | - | `Content-Type` header for the request body (e.g. `application/json`, `application/xml`, `text/plain`). Different content types are supported; when set, the body is preserved **byte-exact** — important for signed request bodies |
| `timeoutSeconds` | number | 30 | Request timeout duration |
| `validateSsl` | boolean | true | SSL certificate validation |

## SSL Configuration

### SSL Validation Enabled (Default)
```json
{
  "validateSsl": true
}
```

### SSL Validation Disabled
```json
{
  "validateSsl": false
}
```

:::warning[Security Warning]
Disable SSL validation only in development environment or trusted internal services.
:::

## Timeout Configuration

```json
{
  "timeoutSeconds": 60
}
```

- Default: 30 seconds

## Property Access

Some properties in the HttpTask class are defined as read-only. Special methods must be used to change these properties:

- **Url**: Changed with `SetUrl(string url)` method
- **Headers**: Changed with `SetHeaders(Dictionary<string, string?> headers)` method; use **AddHeader(string name, string value)** and **RemoveHeader(string name)** to add or remove individual headers
- **Body**: Changed with `SetBody(dynamic body)` method
- **RawBody**: Changed with `SetRawBody(string? raw)`; `null` falls back to `Body`
- **ContentType**: Changed with `SetContentType(string? contentType)`; empty/`null` falls back to the `Content-Type` header or the default (`application/json`)
- **Multipart**: Built with `AddMultipartFile(...)`, `AddMultipartField(...)` and cleared with `ClearMultipart()` (script only; see below)
- **Method**: Direct assignment can be made
- **TimeoutSeconds**: Read-only (also set in definition file)
- **ValidateSSL**: Read-only (also set in definition file)

:::info[Header forwarding — v0.0.99]
- **`X-Request-Id`** is no longer reserved (**fill-if-absent**): a non-empty value from the mapping / `headers` is sent as is; otherwise vNext's own request id is forwarded. For APIs that need a unique UUID per call, set it in the mapping (`Guid.NewGuid()`).
- **Credential headers** `sub`, `act_sub`, `position`, `client_id`, `role` are forwarded from the caller's request when the mapping leaves them absent or empty; a mapping value wins. Values over 1024 characters or with control characters, and roles resolved by morph-idm, are never forwarded.
:::

## Body precedence and multipart/form-data

<sup>New</sup> v0.0.107 — An HTTP task (type `6` and the deprecated type `22`) can now send a `multipart/form-data` body ([#1355](https://github.com/burgan-tech/vnext/pull/1355)). `Body` / `RawBody` are strings sent as UTF-8, so a file's bytes cannot travel through them (every byte above `0x7F` would be re-encoded); a service that takes an upload (`curl -F "file=@scan.pdf"`) is reached with **multipart parts** that a mapping script adds in the task's `InputHandler`.

The body is chosen in this order:

1. **Multipart** — with at least one part the request is sent as `multipart/form-data` (the runtime picks the boundary). `Body`, `RawBody`, `contentType` and a `Content-Type` header are then **ignored**.
2. **`rawBody`** — when not empty, sent verbatim as UTF-8.
3. **`body`** — serialized as JSON.

A `GET` sends no body in any case.

| Method | Description |
|---|---|
| `AddMultipartFile(string name, byte[] content, string? fileName = null, string? contentType = null)` | Adds a file part; the bytes are sent **unchanged**. `fileName` defaults to `name`, `contentType` to `application/octet-stream`. An invalid media type throws `ArgumentException` in the script right away |
| `AddMultipartField(string name, string? value)` | Adds a UTF-8 text part; `null` is sent as an empty value. Parts go out in the order they were added |
| `ClearMultipart()` | Drops every part; the request falls back to `RawBody` / `Body` |

```csharp
public Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
{
    var http = (HttpTask)task;
    string base64 = context.Instance.Data.document.content;   // base64 file content
    http.AddMultipartFile("file", Convert.FromBase64String(base64), "scan.pdf", "application/pdf");
    http.AddMultipartField("source", "factoring");            // optional text fields, in order
    return Task.FromResult(new ScriptResponse());
}
```

- **Parts exist only at run time.** A task definition cannot declare them; the component schema is unchanged. A script holding an `x-storage` handle reads the bytes with `GetFileAsync` first (see [File Fields](/docs/how-to/file-fields)).
- **The bytes are not written to the task journal** (it records the task reference and the input handler's response). A script that also returns the bytes in its `ScriptResponse` stores them there.
- **Size.** Nothing in the runtime caps what a script attaches; a call holds the bytes in memory, and every path that serializes the binding (the Remote envelope, the JSON local invokers) holds them again as base64 (×1.33). In practice the file came in through a request body, so Kestrel's 10 MiB request cap (≈ 7.5 MiB of file as base64) is met first; on the Remote path the envelope also passes the Dapr sidecar's `--max-body-size`.

:::warning[Rollout order when http is routed Remote]
HTTP tasks run Local (in Orchestration) by default and need nothing more. An environment that routes `http` Remote must upgrade **Execution before or together with Orchestration**: an older Execution host ignores the unknown `Multipart` member and sends the request with **no body**. See [Task Invocation](/docs/configuration/task-invocation).
:::

## Mapping Examples

### Input Mapping

```csharp
public async Task<ScriptResponse> InputHandler(WorkflowTask task, ScriptContext context)
{
    var httpTask = task as HttpTask;
    
    // Change URL parameters
    httpTask.SetUrl(httpTask.Url.Replace("{userId}", context.Instance.Data.userId.ToString()));
    
    // Add authorization header
    var headers = new Dictionary<string, string?>
    {
        ["Content-Type"] = "application/json"
    };
    
    httpTask.SetHeaders(headers);
    
    // Prepare request body
    if (httpTask.Method != "GET")
    {
        var requestBody = new
        {
            name = context.Instance.Data.name,
            email = context.Instance.Data.email,
            timestamp = DateTime.UtcNow
        };
        
        httpTask.SetBody(requestBody);
    }
    
    return new ScriptResponse()
}
```

### Output Mapping

```csharp
public async Task<ScriptResponse> OutputHandler(ScriptContext context)
{
     var output = new ScriptResponse();
     var response = context.Body;
    if (response.isSuccess)
    {
        // Successful response processing
        var userData = response.data;
        
        output.Data = new
        {
            userId = userData.id,
            created = userData.createdAt,
            status = "created",
            responseHeaders = response.headers,
            executionTime = response.executionDurationMs
        };
    }
    else
    {
        // Error condition processing
        output.Data = new
        {
            error = response.errorMessage,
            statusCode = response.statusCode,
            failed = true
        };
    }
    
    return output;
}
```

## Standard Response

HTTP Task returns the following standard response structure:

```csharp
{
    "Data": { /* API response data */ },
    "StatusCode": 200,
    "IsSuccess": true,
    "ErrorMessage": null,
    "Headers": {
        "content-type": "application/json",
        "content-length": "156"
    },
    "Metadata": {
        "Url": "https://api.example.com/users",
        "Method": "POST",
        "ReasonPhrase": "OK"
    },
    "ExecutionDurationMs": 245,
    "TaskType": "Http"
}
```

### Successful Response
- `IsSuccess`: true
- `StatusCode`: 2xx HTTP status code
- `Data`: Deserialized response data
- `Headers`: Response headers
- `ExecutionDurationMs`: Request duration

### Error Response
- `IsSuccess`: false
- `StatusCode`: HTTP error code (4xx, 5xx)
- `ErrorMessage`: Error description
- `Metadata`: Additional error information

## Error Scenarios

### HTTP Error (4xx, 5xx)
```json
{
  "IsSuccess": false,
  "StatusCode": 404,
  "ErrorMessage": "HTTP request failed with status 404: Not Found",
  "Metadata": {
    "Url": "https://api.example.com/users/999",
    "Method": "GET",
    "ReasonPhrase": "Not Found",
    "ResponseContent": "{\"error\": \"User not found\"}"
  }
}
```

### Network Error
```json
{
  "IsSuccess": false,
  "ErrorMessage": "The remote name could not be resolved: 'invalid-domain.com'",
  "Metadata": {
    "Url": "https://invalid-domain.com/api",
    "Method": "POST"
  }
}
```

### Timeout Error
```json
{
  "IsSuccess": false,
  "ErrorMessage": "HTTP request was cancelled",
  "Metadata": {
    "Url": "https://slow-api.com/endpoint",
    "Method": "GET",
    "Cancelled": true
  }
}
```

## Best Practices

### 1. URL Parameters
```csharp
// ✅ Correct - Change with SetUrl method in input mapping
httpTask.SetUrl(httpTask.Url.Replace("{id}", context.Data.id.ToString()));

// ❌ Wrong - Fixed URL
httpTask.SetUrl("https://api.com/users/123");
```

### 2. Request Body
```csharp
// ✅ Correct - Structured object with SetBody method
var requestData = new
{
    data = context.Instance.Data.payload,
    metadata = new { timestamp = DateTime.UtcNow }
};
httpTask.SetBody(requestData);

// ❌ Wrong - String serialization
httpTask.SetBody(JsonSerializer.Serialize(data));
```

### 4. Error Control
```csharp
// ✅ Correct - Check response
 public async Task<ScriptResponse> OutputHandler(ScriptContext context)
    {
        try
        {
            var statusCode = GetStatusCodeFromResponse(context);
            var responseData = GetResponseDataFromContext(context);

            // Successful check
            if (statusCode >= 200 && statusCode < 300)
            {
                var deviceRegistration = new
                {
                    checkedAt = DateTime.UtcNow,
                    isRegistered = responseData?.isRegistered ?? false
                };

                return new ScriptResponse
                {
                    Data = new
                    {
                        deviceRegistration = deviceRegistration
                    }
                };
            }
            else
            {
                var errorInfo = ExtractErrorInformation(context, statusCode);
                
                var deviceRegistration = new
                {
                    checkedAt = DateTime.UtcNow,
                    isRegistered = false,
                    error = errorInfo.message,
                    errorCode = errorInfo.code,
                    errorDescription = errorInfo.description,
                    statusCode = statusCode
                };

                return new ScriptResponse
                {
                    Data = new
                    {
                        deviceRegistration = deviceRegistration
                    }
                };
            }
        }
        catch (Exception ex)
        {
            return new ScriptResponse
            {
                Data = new
                {
                    deviceRegistration = new
                    {
                        checkedAt = DateTime.UtcNow,
                        isRegistered = false,
                        error = "Internal processing error",
                        errorCode = "processing_error",
                        errorDescription = ex.Message
                    }
                }
            };
        }
    }

 #region Helper Methods

    private static int GetStatusCodeFromResponse(ScriptContext context)
    {
        if (context.Body?.statusCode != null)
            return (int)context.Body.statusCode;

        return 200;
    }

    private static dynamic? GetResponseDataFromContext(ScriptContext context)
    {
        if (context.Body?.data != null)
            return context.Body.data;

        if (context.Body != null && context.Body.statusCode == null)
            return context.Body;

        return null;
    }
    
    private static (string message, string code, string description) ExtractErrorInformation(ScriptContext context, int statusCode)
    {
        var errorData = context.Body?.data?.error ?? null;
        
        string message = "Device validation failed";
        string code = "invalid_device";
        string description = "The device credentials provided are invalid";

        if (errorData != null)
        {
            message = errorData.message ?? message;
            code = errorData.code ?? code;
            description = errorData.description ?? description;
        }
        else if (statusCode == 401)
        {
            code = "unauthorized_device";
            description = "Device authentication failed";
        }
        else if (statusCode == 403)
        {
            code = "access_denied";
            description = "Device access denied";
        }
        else if (statusCode >= 500)
        {
            code = "server_error";
            description = "Internal server error during device validation";
        }

        return (message, code, description);
    }
    

    #endregion
```

### 5. Performance
- Set timeout values realistically
- Don't add unnecessary headers
- Process response data as needed


## Common Problems

### Problem: SSL Certificate Error
**Solution:** Set `validateSsl: false` (only for development)

### Problem: Timeout
**Solution:** Increase the `timeoutSeconds` value

### Problem: 401 Unauthorized
**Solution:** Check the Authorization header

### Problem: JSON Parse Error
**Solution:** Check response content-type and format