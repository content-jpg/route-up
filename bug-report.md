# Bug Report: Mini To-Do Application

## Critical Bugs Found

### 1. **localStorage Parse Error (Line 24)**
```javascript
let todos = JSON.parse(localStorage.getItem("todos"));
```
**Issue:** Crashes if localStorage is empty or contains invalid JSON.
- When `localStorage.getItem("todos")` returns `null`, `JSON.parse(null)` returns `null`, not an array
- Subsequent operations expect `todos` to be an array, causing crashes

**Fix:**
```javascript
let todos = JSON.parse(localStorage.getItem("todos")) || [];
```

---

### 2. **Wrong Form ID (Line 26)**
```javascript
const form = document.getElementById("todoFrom");
```
**Issue:** Typo in ID - should be `"todoForm"` not `"todoFrom"`
- HTML defines `id="todoForm"` but JavaScript looks for `"todoFrom"`
- Results in `form` being `null`, causing crash on line 44

**Fix:**
```javascript
const form = document.getElementById("todoForm");
```

---

### 3. **localStorage Key Mismatch (Line 30)**
```javascript
localStorage.setItem("todo", JSON.stringify(todos));
```
**Issue:** Saves to key `"todo"` but loads from key `"todos"` (line 24)
- Data is never properly persisted/retrieved
- Creates orphaned data in localStorage

**Fix:**
```javascript
localStorage.setItem("todos", JSON.stringify(todos));
```

---

### 4. **XSS Vulnerability (Line 39)**
```javascript
li.innerHTML = `
  <span class="text">${t.text}</span>
  ...
`;
```
**Issue:** User input inserted directly into HTML without sanitization
- Allows XSS attacks (e.g., entering `<img src=x onerror=alert('XSS')>`)
- Security vulnerability

**Fix:**
```javascript
const span = document.createElement("span");
span.className = "text";
span.textContent = t.text; // textContent escapes HTML
li.appendChild(span);

const toggleBtn = document.createElement("button");
toggleBtn.dataset.action = "toggle";
toggleBtn.dataset.index = idx;
toggleBtn.textContent = "Toggle";
li.appendChild(toggleBtn);

const deleteBtn = document.createElement("button");
deleteBtn.dataset.action = "delete";
deleteBtn.dataset.index = idx;
deleteBtn.textContent = "Delete";
li.appendChild(deleteBtn);
```

---

### 5. **Missing preventDefault() (Line 46)**
```javascript
form.addEventListener("submit", (e) => {
  const text = input.value.trim();
  ...
});
```
**Issue:** Form submission causes page refresh
- Browser's default form submit behavior reloads the page
- All state is lost

**Fix:**
```javascript
form.addEventListener("submit", (e) => {
  e.preventDefault();
  const text = input.value.trim();
  ...
});
```

---

### 6. **Off-by-One Delete Error (Line 68)**
```javascript
if (action === "delete") {
  todos.splice(index + 1, 1);
  ...
}
```
**Issue:** Deletes wrong item due to `index + 1`
- Should be `todos.splice(index, 1)` to delete the clicked item
- Currently deletes the next item in the list

**Fix:**
```javascript
if (action === "delete") {
  todos.splice(index, 1);
  save();
  render();
}
```

---

## Summary

**Total Bugs Found:** 6

**Severity Breakdown:**
- **Critical (crashes app):** 3 bugs (#1, #2, #5)
- **High (data loss/corruption):** 2 bugs (#3, #6)
- **Security:** 1 bug (#4)

**Impact:**
- App will crash immediately on load if localStorage is empty
- App will crash when trying to add tasks (form is null)
- Tasks won't persist correctly between sessions
- Wrong tasks get deleted
- Vulnerable to XSS attacks
- Page refreshes on form submit (if form wasn't null)

All bugs must be fixed for the application to function properly.
