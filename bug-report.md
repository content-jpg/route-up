# Bug Report: Mini To-Do App

## Critical Bugs Found

### 1. **localStorage Crash on Initial Load**
- **Location:** Line 27
- **Issue:** `JSON.parse(localStorage.getItem("todos"))` will crash if localStorage is empty (returns `null`) or contains invalid JSON
- **Impact:** App crashes on first load
- **Fix:** Add null check and fallback to empty array

### 2. **Form ID Typo**
- **Location:** Line 30
- **Issue:** `document.getElementById("todoFrom")` - typo in ID (should be `"todoForm"`)
- **Impact:** Form is `null`, causing crash when trying to add event listener
- **Fix:** Change to `"todoForm"`

### 3. **localStorage Key Mismatch**
- **Location:** Line 35
- **Issue:** Saving with key `"todo"` but loading with key `"todos"`
- **Impact:** Data is never persisted correctly between sessions
- **Fix:** Use consistent key `"todos"` in both places

### 4. **Missing preventDefault()**
- **Location:** Line 50
- **Issue:** Form submit handler doesn't call `e.preventDefault()`
- **Impact:** Page refreshes on form submission, losing all data
- **Fix:** Add `e.preventDefault()` at the start of the handler

### 5. **XSS Vulnerability**
- **Location:** Line 45
- **Issue:** Using `innerHTML` with user input `${t.text}` without sanitization
- **Impact:** Security vulnerability - malicious scripts can be injected
- **Fix:** Use `textContent` instead of `innerHTML` for user data

### 6. **Off-by-One Delete Bug**
- **Location:** Line 75
- **Issue:** `todos.splice(index + 1, 1)` deletes the wrong item
- **Impact:** Deletes the next item instead of the clicked one
- **Fix:** Change to `todos.splice(index, 1)`

### 7. **Null Reference Error in render()**
- **Location:** Line 41
- **Issue:** `todos.forEach()` will crash if `todos` is `null`
- **Impact:** App crashes if localStorage initialization fails
- **Fix:** Already handled by fixing bug #1

## Summary
- **Total Bugs:** 7 (6 unique fixes needed)
- **Critical:** 5 (cause crashes or data loss)
- **Security:** 1 (XSS vulnerability)
- **Logic Error:** 1 (off-by-one)
