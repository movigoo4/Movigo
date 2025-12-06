# Backend Redirect Issue - Debugging Guide

## Current Issue
Backend is redirecting to itself (port 5000) instead of React app (port 3000).

## Steps to Debug

### 1. Start Backend Server
```bash
npm run server
```

You should see:
```
✅ PayU backend server running on port 5000
```

### 2. Test Backend is Working
Open browser: `http://localhost:5000`

You should see:
```json
{
  "message": "PayU Backend Server is running",
  "endpoints": {
    "/api/create-payment": "POST - Create payment hash",
    "/payu-callback": "POST/GET - Handle PayU callback"
  },
  "note": "This server handles PayU callbacks and redirects to React app on port 3000"
}
```

### 3. Test Redirect Manually
Open a new terminal and run:
```bash
curl -X POST http://localhost:5000/payu-callback -H "Content-Type: application/x-www-form-urlencoded" -d "status=success&txnid=TEST123&amount=100"
```

**Expected Backend Console Output:**
```
📥 Received PayU callback (POST): { status: 'success', txnid: 'TEST123', amount: '100' }
🔄 Redirecting to: http://localhost:3000/?status=success&txnid=TEST123&amount=100&...
```

### 4. Check What PayU is Actually Sending

When you make a real payment, check the backend console. Look for:
```
📥 Received PayU callback (POST): { ... }
```

**If you see this on port 5000 root:**
```
⚠️ Received POST to root /
```
This means PayU is sending to `http://localhost:5000/` instead of `http://localhost:5000/payu-callback`

## Common Issues & Fixes

### Issue 1: PayU Redirecting to Wrong URL

**Check your App.js console logs before payment:**
```javascript
🔗 PayU Return URLs - Success: http://localhost:5000/payu-callback
```

If it shows something else, the URLs are wrong.

**Fix in App.js (line 422-424):**
```javascript
const backendUrl = 'http://localhost:5000';
const surl = `${backendUrl}/payu-callback`;
const furl = `${backendUrl}/payu-callback`;
```

### Issue 2: Backend Not Redirecting

**Check backend logs:**
- Should see: `🔄 Redirecting to: http://localhost:3000/?...`
- If not, the redirect code isn't running

**Verify redirect code in service.js (line 122-126):**
```javascript
const redirectUrl = `http://localhost:3000/?${queryParams}`;
console.log("🔄 Redirecting to:", redirectUrl);
res.redirect(302, redirectUrl);
```

### Issue 3: Browser Stays on Port 5000

**Possible causes:**
1. Browser security blocking redirect
2. CORS issue
3. PayU sending to wrong endpoint

**Solution:** Check browser console (F12) for errors

## Manual Test Flow

1. **Start both servers:**
```bash
npm run dev
```

2. **Make a payment**

3. **Watch backend console for:**
```
📥 Received PayU callback (POST): { status: 'success', ... }
🔄 Redirecting to: http://localhost:3000/?status=success&...
```

4. **Watch browser:**
- Should redirect from PayU → port 5000 → port 3000
- Final URL should be: `http://localhost:3000/?status=success&...`

5. **Watch React console for:**
```
PayU Response Handler - Status: success TxnID: MOVIGO-xxx
✅ PayU Payment Successful for txnid: MOVIGO-xxx
```

## If Still Not Working

### Check Network Tab (F12 → Network)
1. Complete payment on PayU
2. Look for requests to `localhost:5000`
3. Check the response - should be a 302 redirect
4. Check if browser follows the redirect to `localhost:3000`

### Verify Backend Code
Run this in backend console after starting server:
```javascript
// This should be defined
console.log(typeof handlePayUCallback); // Should output: "function"
```

## Alternative Solution: Direct React Handling

If backend redirect keeps failing, we can try having PayU redirect directly to React:

**In App.js, change lines 422-424 to:**
```javascript
const baseUrl = `${window.location.protocol}//${window.location.host}`;
const surl = baseUrl;
const furl = baseUrl;
```

**Note:** This only works if PayU supports GET redirects. Some PayU configurations only support POST.

## Contact Support

If none of this works, check:
1. PayU dashboard settings - verify callback URL format
2. PayU test environment documentation
3. Check if PayU requires specific URL format
