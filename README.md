// Function to process the products
function processProducts(products) {
  // Step 1: Use map() to extract the product names
  const productNames = products.map(product => product.name);

  // Step 2: Use forEach() to log based on the price
  products.forEach(product => {
    if (product.price > 50) {
      console.log(`${product.name} is above $50`);
    } else {
      console.log(`${product.name} is below $50`);
    }
  });

  // Return the array of product names (optional)
  return productNames;
}

// Example Input
const products = [
  { name: "Laptop", price: 1000 },
  { name: "Mouse", price: 20 }
];

// Function call
processProducts(products);
