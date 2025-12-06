# PayU Integration Testing Guide

## Quick Test Steps

### 1. Start Your Application
```bash
cd movigo-app
npm start
```

### 2. Test Payment Flow
1. Navigate to your app: `http://localhost:3000`
2. Select a movie and show
3. Choose seats
4. Enter contact information
5. Click "Pay" button

### 3. Watch Console Logs
Open browser console (F12) and look for these logs:

**Before Payment:**
```
✅ Booking data saved to localStorage
🔗 PayU Return URLs - Success: http://localhost:3000 Failure: http://localhost:3000
💳 Initiating PayU payment with txnid: MOVIGO-xxx amount: xxx
🚀 Submitting payment form to PayU...
```

**After Payment (on return):**
```
PayU Response Handler - Status: success TxnID: MOVIGO-xxx
Stored Booking Data exists: true
✅ PayU Payment Successful for txnid: MOVIGO-xxx
Waiting for user authentication...
✅ User authenticated, finalizing booking...
```

### 4. PayU Test Payment
On PayU test page, use these test cards:

**Success Transaction:**
- Card Number: `5123456789012346`
- CVV: `123`
- Expiry: Any future date
- Name: Any name

**Failed Transaction:**
- Card Number: `4111111111111111`
- CVV: `123`
- Expiry: Any future date
- Name: Any name

### 5. Verify Success
After successful payment:
- ✅ You should be back on your app homepage
- ✅ URL should be clean: `http://localhost:3000` (query params removed)
- ✅ Booking should appear in "My Bookings" section
- ✅ Console shows: "✅ User authenticated, finalizing booking..."

## Common Issues & Solutions

### Issue 1: Not Redirecting Back
**Symptom:** Stuck on PayU page after payment

**Check:**
```javascript
// In console, before payment, verify:
console.log(window.location.protocol); // Should be "http:" or "https:"
console.log(window.location.host);     // Should be "localhost:3000" or your domain
```

**Solution:** Already fixed in the code. The URLs now use absolute format.

### Issue 2: Redirects but Booking Not Saved
**Symptom:** Returns to app but no booking created

**Check localStorage:**
```javascript
// In console after redirect:
localStorage.getItem('movigoPendingBooking'); // Should return booking data
```

**Check authentication:**
```javascript
// In console:
firebase.auth().currentUser; // Should not be null
```

### Issue 3: Console Shows Warnings
**Symptom:** See "⚠️ PayU response received but no pending booking data"

**Cause:** localStorage was cleared or booking data wasn't saved

**Solution:** 
1. Clear browser cache
2. Try payment flow again
3. Don't close/refresh during payment

## Debug Checklist

Before reporting issues, verify:

- [ ] Console shows: "✅ Booking data saved to localStorage"
- [ ] Console shows correct return URLs with protocol and domain
- [ ] PayU test page loads successfully
- [ ] After payment, URL contains `?status=success&txnid=...`
- [ ] Console shows: "PayU Response Handler - Status: success"
- [ ] User is authenticated (check Firebase Auth)
- [ ] No errors in console (red text)

## Production Testing

When deploying to production:

1. **Update PayU Credentials** in `App.js`:
```javascript
const PAYU_KEY = "YOUR_LIVE_KEY";
const PAYU_SALT = "YOUR_LIVE_SALT";
const PAYU_URL = "https://secure.payu.in/_payment";
```

2. **Test with Real Domain:**
- URLs will automatically use: `https://yourdomain.com`
- Verify in console logs before payment

3. **Use Real Payment Methods:**
- Test with actual credit/debit cards
- Verify transactions in PayU dashboard

## Expected Console Output (Full Flow)

```
// Payment Initiation
✅ Booking data saved to localStorage
🔗 PayU Return URLs - Success: http://localhost:3000 Failure: http://localhost:3000
💳 Initiating PayU payment with txnid: MOVIGO-1234567890 amount: 165.00
🚀 Submitting payment form to PayU...

// [User completes payment on PayU]

// Return to App
PayU Response Handler - Status: success TxnID: MOVIGO-1234567890
Stored Booking Data exists: true
✅ PayU Payment Successful for txnid: MOVIGO-1234567890
Waiting for user authentication...
✅ User authenticated, finalizing booking...

// [Booking saved to Firebase]
```

## Need Help?

If you see any errors:
1. Copy the full console output
2. Note the exact step where it fails
3. Check the error message
4. Refer to PAYU_FIX_SUMMARY.md for detailed troubleshooting

## Quick Commands

```bash
# Start app
npm start

# Clear cache and restart
npm start -- --reset-cache

# Check if backend is needed
# (Current implementation doesn't require backend for testing)
```
