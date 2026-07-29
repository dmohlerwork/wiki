# Copy Text as Shown (current pageload only)
Enter into web browser developer console.
```
document.addEventListener("copy", e => {
  const text = window.getSelection()?.toString();
  if (!text?.trim()) return;
  e.preventDefault();
  e.stopImmediatePropagation();
  e.clipboardData.setData("text/plain", text);
}, true);
```