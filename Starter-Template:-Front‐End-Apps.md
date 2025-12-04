### index.html

```html
<!DOCTYPE html>

<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Bootstrap CSS -->
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/css/bootstrap.min.css">

  <!-- Bootstrap Icons -->
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">

  <!-- Custom CSS -->
  <link rel="stylesheet" href="styles/styles.css">

  <title>Web Project</title>
</head>

<body>

  <!-- Simple navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container-fluid">
      <a class="navbar-brand" href="index.html">My App</a>
    </div>
  </nav>

  <main class="container my-4">
    <h1>My New Project</h1>
    <div id="card-container" class="row g-3"></div>
  </main>

  <script src="scripts/app.js" defer></script>
</body>
</html>
```

### styles.css

```css
body {
  background-color: #f8f7f3;
  font-family: Arial, sans-serif;
}

.card {
  border: 1px solid #d6ceb8;
  border-radius: 8px;
  background: #ffffff;
}

.navbar-brand {
  font-weight: bold;
}
```

### app.js

```js
document.addEventListener("DOMContentLoaded", () => {
  loadData();
});

async function loadData() {
  try {
    const res = await fetch("assets/data/data.json");
    const data = await res.json();
    renderCards(data.items);
  } catch (err) {
    console.error("Data failed to load:", err);
  }
}

function renderCards(items) {
  const container = document.getElementById("card-container");
  container.innerHTML = "";

  items.forEach(item => {
    const card = document.createElement("div");
    card.className = "col-md-4";

    card.innerHTML = `
      <div class="card p-3">
        <h5>${item.title}</h5>
        <p>${item.description}</p>
      </div>
    `;

    container.appendChild(card);
  });
}
```

## data.json

```json
{
  "items": [
    {
      "title": "Sample Item",
      "description": "This is a reusable template item."
    }
  ]
}
```



