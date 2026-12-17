const starterItems = [
  { id: 1, name: "Wireless Headphones", sku: "AUD-2041", category: "Audio", stock: 142, price: 89.99 },
  { id: 2, name: "Smart Watch Series 5", sku: "ELC-1038", category: "Electronics", stock: 38, price: 249.99 },
  { id: 3, name: "USB-C Charging Hub", sku: "ACC-5082", category: "Accessories", stock: 12, price: 49.99 },
  { id: 4, name: "Portable Speaker", sku: "AUD-2084", category: "Audio", stock: 0, price: 79.99 },
  { id: 5, name: "Mechanical Keyboard", sku: "ELC-1172", category: "Electronics", stock: 64, price: 129.99 }
];

let items = JSON.parse(localStorage.getItem("stockly-items")) || starterItems;

const rows = document.querySelector("#inventoryRows");
const search = document.querySelector("#globalSearch");
const categoryFilter = document.querySelector("#categoryFilter");
const modalBackdrop = document.querySelector("#modalBackdrop");

function formatMoney(value) {
  return new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(value);
}

function getStatus(stock) {
  if (stock === 0) return { label: "Out of stock", className: "out-stock" };
  if (stock <= 20) return { label: "Low stock", className: "low-stock" };
  return { label: "In stock", className: "in-stock" };
}

function saveAndRender() {
  localStorage.setItem("stockly-items", JSON.stringify(items));
  render();
}

function render() {
  const term = search.value.trim().toLowerCase();
  const category = categoryFilter.value;
  const visible = items.filter(item =>
    (category === "all" || item.category === category) &&
    (!term || `${item.name} ${item.sku} ${item.category}`.toLowerCase().includes(term))
  );

  rows.innerHTML = visible.map(item => {
    const status = getStatus(item.stock);
    const initials = item.name.split(" ").slice(0, 2).map(word => word[0]).join("").toUpperCase();
    return `<tr>
      <td><div class="product-cell"><span class="product-icon">${initials}</span>${item.name}</div></td>
      <td class="sku">${item.sku}</td>
      <td>${item.category}</td>
      <td><div class="stock-control"><button data-action="decrease" data-id="${item.id}" aria-label="Decrease ${item.name} stock">−</button><strong>${item.stock}</strong><button data-action="increase" data-id="${item.id}" aria-label="Increase ${item.name} stock">+</button></div></td>
      <td><span class="status ${status.className}">${status.label}</span></td>
      <td class="price">${formatMoney(item.price)}</td>
      <td><button class="more-button" data-action="remove" data-id="${item.id}" aria-label="Remove ${item.name}">···</button></td>
    </tr>`;
  }).join("");

  document.querySelector("#totalProducts").textContent = items.length;
  document.querySelector("#stockValue").textContent = formatMoney(items.reduce((sum, item) => sum + item.stock * item.price, 0));
  document.querySelector("#lowStock").textContent = items.filter(item => item.stock > 0 && item.stock <= 20).length;
  document.querySelector("#outOfStock").textContent = items.filter(item => item.stock === 0).length;
  document.querySelector("#itemCount").textContent = `${visible.length} ${visible.length === 1 ? "item" : "items"}`;
}

function showToast(message) {
  const toast = document.querySelector("#toast");
  toast.textContent = message;
  toast.classList.add("show");
  window.setTimeout(() => toast.classList.remove("show"), 2200);
}

function openModal() {
  modalBackdrop.hidden = false;
  document.querySelector('[name="name"]').focus();
}

function closeModal() {
  modalBackdrop.hidden = true;
  document.querySelector("#itemForm").reset();
}

document.querySelector("#addItemButton").addEventListener("click", openModal);
document.querySelector("#closeModal").addEventListener("click", closeModal);
document.querySelector("#cancelModal").addEventListener("click", closeModal);
modalBackdrop.addEventListener("click", event => { if (event.target === modalBackdrop) closeModal(); });

document.querySelector("#itemForm").addEventListener("submit", event => {
  event.preventDefault();
  const form = new FormData(event.currentTarget);
  const name = form.get("name").trim();
  const sku = form.get("sku").trim();
  items.push({
    id: Date.now(),
    name,
    sku,
    category: form.get("category"),
    stock: Number(form.get("stock")),
    price: Number(form.get("price"))
  });
  closeModal();
  saveAndRender();
  showToast(`${name} added to inventory`);
});

rows.addEventListener("click", event => {
  const button = event.target.closest("button[data-action]");
  if (!button) return;
  const id = Number(button.dataset.id);
  const item = items.find(entry => entry.id === id);
  if (!item) return;

  if (button.dataset.action === "increase") item.stock += 1;
  if (button.dataset.action === "decrease") item.stock = Math.max(0, item.stock - 1);
  if (button.dataset.action === "remove") {
    if (confirm(`Remove ${item.name} from inventory?`)) {
      items = items.filter(entry => entry.id !== id);
      showToast(`${item.name} removed`);
    } else {
      return;
    }
  }
  saveAndRender();
});

search.addEventListener("input", render);
categoryFilter.addEventListener("change", render);

document.querySelector("#exportButton").addEventListener("click", () => {
  const header = "Product,SKU,Category,Stock,Price,Status";
  const lines = items.map(item => {
    const status = getStatus(item.stock).label;
    return [`"${item.name.replaceAll('"', '""')}"`, item.sku, item.category, item.stock, item.price, status].join(",");
  });
  const blob = new Blob([[header, ...lines].join("\n")], { type: "text/csv" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = "stockly-inventory.csv";
  link.click();
  URL.revokeObjectURL(url);
  showToast("Inventory exported");
});

document.querySelectorAll(".nav-item").forEach(button => {
  button.addEventListener("click", () => {
    document.querySelectorAll(".nav-item").forEach(item => item.classList.remove("active"));
    button.classList.add("active");
    const page = button.dataset.page;
    document.querySelector("#pageTitle").textContent = page;
    document.querySelector(".sidebar").classList.remove("open");
  });
});

document.querySelector(".menu-button").addEventListener("click", () => {
  document.querySelector(".sidebar").classList.toggle("open");
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape" && !modalBackdrop.hidden) closeModal();
});

render();
