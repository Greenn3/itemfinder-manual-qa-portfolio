# Bug Report: Google Ads resource fails to load on homepage

**ID:** BUG-002  
**Environment:** Chrome 128 / Windows 10 / Production  
**Severity:** Low  
**Priority:** P3  

## Preconditions
- Homepage is opened in Chrome.

## Steps to Reproduce
1. Open Chrome.
2. Go to [https://itemfinder.mrhonse.com/](https://itemfinder.mrhonse.com/).
3. Open Developer Tools (F12) → Console tab.
4. Observe the network/console log.

## Expected Result
- No errors or failed requests in console.

## Actual Result
- Console shows:
Failed to load resource: the server responded with a status of 403 (ads?client=ca-pub-96…)


## Evidence
 Screenshot: ../screenshots/BUG-002-console-ad-error.png


## Notes
- This appears to be a blocked Google Ads resource.
- No impact on core functionality, but may indicate a configuration issue.
