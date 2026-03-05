# Usage

NexusVault operates via standard HTTP requests. Below is a Vanilla JavaScript example of instantiating a secure document upload utilizing modern fetch API logic.

```javascript
// Initialize secure payload transfer
const uploadDocument = async (payload) => {
  const response = await fetch('/api/v1/vault/secure-upload', {
    method: 'POST',
    headers: {
      'Authorization': 'Bearer YOUR_ENTERPRISE_TOKEN',
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(payload)
  });
  return response.json();
};

<br>
<hr>
&copy; 2026 NexusVault Systems