# Saiket-Systems_Task-2
Design a product card using HTML and CSS. Include an image, product name, price, and an "Add to Cart" button. Style the card with CSS to ensure proper alignment and add hover effects to the button for a polished look

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Product Card</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f4f6f8;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

/* Product Card */
.card{
    width:280px;
    background:white;
    border-radius:12px;
    box-shadow:0 4px 12px rgba(0,0,0,0.1);
    overflow:hidden;
    text-align:center;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-8px);
    box-shadow:0 8px 20px rgba(0,0,0,0.2);
}

/* Image */
.card img{
    width:100%;
    height:200px;
    object-fit:cover;
}

/* Content */
.card-content{
    padding:15px;
}

.product-name{
    font-size:18px;
    font-weight:bold;
    margin:10px 0;
}

.price{
    color:#27ae60;
    font-size:16px;
    margin-bottom:15px;
}

/* Button */
.btn{
    display:inline-block;
    padding:10px 18px;
    border:none;
    border-radius:6px;
    background:#007bff;
    color:white;
    font-size:14px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    background:#0056b3;
    transform:scale(1.05);
}
</style>

</head>
<body>

<div class="card">
    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30" alt="Product Image">
    
    <div class="card-content">
        <div class="product-name">Smart Watch</div>
        <div class="price">₹2,999</div>
        <button class="btn">Add to Cart</button>
    </div>
</div>

</body>
</html>
