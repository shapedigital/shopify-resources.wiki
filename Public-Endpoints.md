# Store
https://www.example.com/meta.json

# Product
### All
https://www.example.com/products/{handle}.js?limit=250

### Specific
https://www.example.com/products/{handle}.js   
https://www.example.com/products/{handle}.json  

# Collection
### All
https://www.example.com/collections.json  
https://www.example.com/collections/all/products.json  

### Specific
https://www.example.com/collections/{handle}.json  
https://www.example.com/collections/{handle}/products.json  

# Recommendations
https://www.example.com/recommendations/products.json?product_id={product-id}  

# Search
https://www.example.com/search/suggest.json?q={query}&resources[type]=product  

# Sections
https://www.example.com?section_id=header  
https://www.example.com?sections=header,footer  
https://www.example.com?sections[]=header&sections[]=footer  
https://www.example.com/products/{handle}?section_id=product-template