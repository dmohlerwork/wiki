Prevent page from modifying text copied to clipboard

Temporary (per page load):
document.addEventListener("copy", e => {
  const text = window.getSelection()?.toString();
  if (!text?.trim()) return;
  e.preventDefault();
  e.stopImmediatePropagation();
  e.clipboardData.setData("text/plain", text);
}, true);