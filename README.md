# 🚀 Web Interception CTF Challenge Writeup

## Challenge Overview
**Category:** Web  
**Difficulty:** Beginner  
**Points:** 100  
**Author:** CTF Organizer  

This challenge tests your ability to intercept HTTP requests, analyze response headers, and decode Base64 encoded data to find a hidden flag.

## Challenge Description
You're presented with a simple web application featuring a "Click to Continue" button. When clicked, it shows "You are almost done", but the real challenge lies in examining the HTTP response headers to find a hidden clue.

## Initial Reconnaissance

### Step 1: Access the Challenge
1. Navigate to the provided URL (typically `http://localhost:8000` or the challenge server)
2. You'll see a modern web interface with a "Click to Continue" button

### Step 2: Interact with the Application
1. Click the "Click to Continue" button
2. Notice the loading animation and the message "You are almost done"
3. This suggests there's more to discover beyond what's visible on the page

## Solution Walkthrough

### Method 1: Burp Suite (Recommended)

#### Step 1: Set Up Burp Suite
1. Start Burp Suite and ensure the proxy is running (default: 127.0.0.1:8080)
2. Configure your browser to use Burp Suite as a proxy
3. Install Burp's CA certificate if using HTTPS

#### Step 2: Intercept the Request
1. Navigate to the challenge website
2. Click the "Click to Continue" button
3. Burp Suite will capture the request to `/next` in the **Proxy** tab
4. Forward the request and examine the response

#### Step 3: Analyze Response Headers
1. In the response, look for the **Response Headers** section
2. You should find a custom header: `X-Hint: TWEtdDAtbGVqZWFuZC1odS15YXdy`

#### Step 4: Decode the Base64
1. Go to Burp Suite's **Decoder** tab
2. Paste the Base64 string: `TWEtdDAtbGVqZWFuZC1odS15YXdy`
3. Select "Base64" encoding and click "Decode"
4. **Result:** `Ma-t0-lejeand-hu-yawr`

#### Step 5: Access the Flag
Navigate to the decoded filename as a URL path:
```
http://websiteurl/Ma-t0-lejeand-hu-yawr
```

**Flag:** `SW{0mg_f-17-Bn0ge?}`

### Method 2: Browser Developer Tools

#### Step 1: Open Developer Tools
- Press `F12` or right-click → "Inspect Element"
- Navigate to the **Network** tab

#### Step 2: Capture the Request
1. Clear the network log (click the clear button)
2. Click the "Click to Continue" button
3. Look for the request to `/next` in the network log
4. Click on the `/next` request to examine it

#### Step 3: Examine Response Headers
1. In the request details, look for the **Response Headers** section
2. You should find a custom header: `X-Hint: TWEtdDAtbGVqZWFuZC1odS15YXdy`

#### Step 4: Decode the Base64
The `X-Hint` header contains a Base64 encoded string. Decode it:
```bash
echo "TWEtdDAtbGVqZWFuZC1odS15YXdy" | base64 -d
```
**Result:** `Ma-t0-lejeand-hu-yawr`

#### Step 5: Access the Flag
Navigate to the decoded filename as a URL path:
```
http://websiteurl/Ma-t0-lejeand-hu-yawr
```

**Flag:** `SW{0mg_f-17-Bn0ge?}`

### Method 3: JavaScript Console

#### Step 1: Open Developer Tools
- Press `F12` and go to the **Console** tab

#### Step 2: Intercept the Response
```javascript
// Override fetch to capture headers
const originalFetch = window.fetch;
window.fetch = function(...args) {
    return originalFetch(...args).then(response => {
        console.log('Response headers:', response.headers);
        return response;
    });
};
```

#### Step 3: Click and Decode
1. Click the "Click to Continue" button
2. In the console, you'll see the headers logged
3. Decode the Base64 string:
```javascript
atob('TWEtdDAtbGVqZWFuZC1odS15YXdy')
```

#### Step 4: Access the Flag
Navigate to the decoded filename:
```
http://websiteurl/Ma-t0-lejeand-hu-yawr
```

## Technical Analysis

### Server-Side Code Analysis
Looking at the Flask server code:

```python
SECRET_FILENAME = "Ma-t0-lejeand-hu-yawr"
SECRET_FILENAME_B64 = base64.b64encode(SECRET_FILENAME.encode()).decode()
FLAG = "SW{0mg_f-17-Bn0ge?}"

@app.route('/next')
def next_step():
    response = jsonify({"message": "You are almost done"})
    response.headers['X-Hint'] = SECRET_FILENAME_B64
    return response

@app.route('/<filename>')
def serve_flag(filename):
    if filename == SECRET_FILENAME:
        return FLAG
    else:
        return f"File not found: {filename}", 404
```

**Key Points:**
- The server encodes the secret filename in Base64
- The encoded filename is sent as an `X-Hint` header in the `/next` response
- The flag is served at the route `/<secret_filename>`

### Frontend Analysis
The HTML/JavaScript makes a simple fetch request to `/next` but doesn't process the response headers, leaving the hint hidden for manual discovery.

## Alternative Solutions

### Using curl
```bash
# Get the response with headers
curl -i http://websiteurl/next

# Decode the Base64 hint
echo "TWEtdDAtbGVqZWFuZC1odS15YXdy" | base64 -d

# Access the flag
curl http://websiteurl/Ma-t0-lejeand-hu-yawr
```

### Using Python
```python
import requests
import base64

# Get the response
response = requests.get('http://websiteurl/next')

# Extract the hint header
hint = response.headers.get('X-Hint')
print(f"Base64 hint: {hint}")

# Decode the hint
filename = base64.b64decode(hint).decode()
print(f"Decoded filename: {filename}")

# Get the flag
flag_response = requests.get(f'http://websiteurl/{filename}')
print(f"Flag: {flag_response.text}")
```

## Learning Objectives

This challenge teaches:
1. **HTTP Headers:** Understanding custom headers and their role in web applications
2. **Base64 Encoding:** Recognizing and decoding Base64 encoded data
3. **Request Interception:** Using browser tools to examine network traffic
4. **Web Debugging:** Leveraging developer tools for security analysis
5. **Information Disclosure:** Finding hidden information in HTTP responses

## Common Mistakes

1. **Not checking headers:** Many players focus only on the response body
2. **Missing the Base64 decoding:** Recognizing the encoding but not decoding it
3. **Wrong URL construction:** Not properly formatting the final URL
4. **Case sensitivity:** The filename is case-sensitive

## Prevention in Real Applications

- **Avoid information disclosure** in response headers
- **Validate all user inputs** before processing
- **Use proper authentication** instead of hidden filenames
- **Implement rate limiting** to prevent enumeration attacks
- **Log and monitor** access to sensitive endpoints

## Tools Used

- Browser Developer Tools (F12)
- Base64 decoder (online or command line)
- Optional: Burp Suite, OWASP ZAP, or similar proxy tools

## Flag
**`SW{0mg_f-17-Bn0ge?}`**

---

*This writeup demonstrates the importance of examining all aspects of HTTP communication, not just the visible content. The challenge successfully combines web development concepts with basic security analysis skills.*
