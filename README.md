<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Darpan Wears</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
body { font-family: Arial; padding: 15px; }
h2 { margin-bottom: 10px; }

#adminPanel { 
  display:none;
  border:1px solid #ccc;
  padding:15px;
  margin-top:10px;
}

input, select {
  width: 95%;
  padding: 8px;
  margin: 6px 0;
  border:1px solid #999;
  border-radius:5px;
}

button {
  padding:10px 20px;
  background:black;
  color:white;
  border:none;
  border-radius:5px;
  margin-top:10px;
}

.product {
  width: 170px;
  border:1px solid #ddd;
  margin:8px;
  padding:10px;
  display:inline-block;
  vertical-align:top;
  border-radius:8px;
}
.product img {
  width:100%;
  height:150px;
  border-radius:8px;
  object-fit:cover;
}
</style>

<script type="module">

/* -------------------- FIREBASE -------------------- */
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";
import { getFirestore, collection, addDoc, getDocs } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";
import { getStorage, ref, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-storage.js";

const firebaseConfig = {
  apiKey: "AIzaSyAyDVRXS20No4Rc5izqOW5v58UdjsVA4qk",
  authDomain: "darpanwears-11.firebaseapp.com",
  projectId: "darpanwears-11",
  storageBucket: "darpanwears-11.firebasestorage.app",
  messagingSenderId: "1039363541288",
  appId: "1:1039363541288:web:97765ee722bd7d2ea4681d",
  measurementId: "G-40F1FM54C8"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
const storage = getStorage(app);


/* -------------------- ADMIN LOGIN -------------------- */
window.openAdmin = function() {
  let p = prompt("Enter Admin Password:");
  if (p === "darpan2008") {
    document.getElementById("adminPanel").style.display = "block";
  } else {
    alert("Wrong Password");
  }
}


/* -------------------- ADD PRODUCT -------------------- */
window.addProduct = async function() {
  const name = document.getElementById("pname").value;
  const price = document.getElementById("pprice").value;
  const cat = document.getElementById("pcat").value;
  const file = document.getElementById("pimg").files[0];

  if (!name || !price || !cat || !file) {
    alert("Fill all fields!");
    return;
  }

  // upload image
  const imgRef = ref(storage, "products/" + file.name);
  await uploadBytes(imgRef, file);
  const imageURL = await getDownloadURL(imgRef);

  // save data
  await addDoc(collection(db, "products"), {
    name: name,
    price: price,
    cat: cat,
    img: imageURL
  });

  alert("Product Added Successfully!");
  loadProducts();
}


/* -------------------- LOAD PRODUCTS -------------------- */
async function loadProducts() {
  const productBox = document.getElementById("products");
  productBox.innerHTML = "Loading...";

  const snap = await getDocs(collection(db, "products"));
  let html = "";

  snap.forEach(doc => {
    let p = doc.data();

    html += `
      <div class="product">
        <img src="${p.img}">
        <h4>${p.name}</h4>
        <p>₹${p.price}</p>
        <p>${p.cat}</p>
        <button onclick="order('${p.name}','${p.price}')">Order</button>
      </div>
    `;
  });

  productBox.innerHTML = html;
}


/* -------------------- WHATSAPP ORDER -------------------- */
window.order = function(name, price) {
  let msg = `Hello, I want to order:\nProduct: ${name}\nPrice: ₹${price}`;
  window.open("https://wa.me/9332307996?text=" + encodeURIComponent(msg));
}


/* Load products on start */
window.onload = loadProducts;

</script>
</head>

<body>

<h2>Darpan Wears</h2>

<button onclick="openAdmin()">Admin Login</button>

<!-- ADMIN PANEL -->
<div id="adminPanel">
  <h3>Add Product</h3>

  <input id="pname" placeholder="Product Name">
  <input id="pprice" placeholder="Price">

  <select id="pcat">
    <option value="T-Shirts">T-Shirts</option>
    <option value="Jackets">Jackets</option>
    <option value="Jeans">Jeans</option>
    <option value="Shoes">Shoes</option>
    <option value="Gadgets">Gadgets</option>
  </select>

  <input type="file" id="pimg">

  <button onclick="addProduct()">Add Product</button>
</div>

<hr>

<h3>Products</h3>
<div id="products"></div>

</body>
</html>
