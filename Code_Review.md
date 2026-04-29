Part 1: Code Review & Debugging

1. Identify Issues

Functional / Technical Issues

No input validation for required fields (name, sku, price, warehouse_id)
No check if request.json is null or malformed
SKU uniqueness is not checked before insert
Price is not validated (negative / invalid / decimal precision issues)
warehouse_id may refer to a non-existing warehouse
initial_quantity is not validated (negative / null / string)
Product and inventory are saved using two separate commits
If second commit fails, product gets created without inventory
No transaction rollback handling
No exception handling for database failures
Product model stores warehouse_id, but requirements mention products can exist in multiple warehouses
Response does not return proper HTTP status codes
No timestamps / audit fields
No logging for debugging production issues

2. Business Impact

Duplicate SKU can break inventory tracking
Invalid prices can cause billing or revenue errors
Negative stock creates incorrect warehouse reports
Partial save creates inconsistent records
Invalid warehouse links break operations
Poor error handling can crash APIs
Current design blocks future multi-warehouse scalability



@RestController
@RequestMapping("/api/products")
public class ProductController {

    @Autowired
    private ProductRepository productRepository;

    @Autowired
    private WarehouseRepository warehouseRepository;

    @Autowired
    private InventoryRepository inventoryRepository;

    @PostMapping
    @Transactional
    public ResponseEntity<?> createProduct(
            @RequestBody ProductRequest request) {

        // Validate request body
        if (request == null) {
            return ResponseEntity
                    .badRequest()
                    .body("Invalid request body");
        }

        if (request.getName() == null ||
            request.getSku() == null ||
            request.getPrice() == null ||
            request.getWarehouseId() == null) {

            return ResponseEntity
                    .badRequest()
                    .body("Required fields missing");
        }

        // Validate price
        if (request.getPrice()
                .compareTo(BigDecimal.ZERO) < 0) {

            return ResponseEntity
                    .badRequest()
                    .body("Price cannot be negative");
        }

        int quantity = request
                .getInitialQuantity() == null
                ? 0
                : request.getInitialQuantity();

        if (quantity < 0) {
            return ResponseEntity
                    .badRequest()
                    .body("Quantity cannot be negative");
        }

        // Check duplicate SKU
        if (productRepository
                .existsBySku(request.getSku())) {

            return ResponseEntity
                    .status(HttpStatus.CONFLICT)
                    .body("SKU already exists");
        }

        // Check warehouse exists
        Optional<Warehouse> warehouseOpt =
                warehouseRepository.findById(
                request.getWarehouseId());

        if (warehouseOpt.isEmpty()) {
            return ResponseEntity
                    .status(HttpStatus.NOT_FOUND)
                    .body("Warehouse not found");
        }

        // Save product
        Product product = new Product();
        product.setName(request.getName());
        product.setSku(request.getSku());
        product.setPrice(request.getPrice());

        productRepository.save(product);

        // Save inventory
        Inventory inventory = new Inventory();
        inventory.setProduct(product);
        inventory.setWarehouse(
                warehouseOpt.get());
        inventory.setQuantity(quantity);

        inventoryRepository.save(inventory);

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(Map.of(
                        "message",
                        "Product created successfully",
                        "product_id",
                        product.getId()
                ));
    }
}



4. Why This Fix Is Better

Validates all required input fields
Ensures SKU uniqueness
Supports decimal prices
Prevents negative quantity values
Checks warehouse existence before insert
Uses a single transaction for consistency
Rolls back on failure
Returns correct HTTP status codes
Better scalable design for multi-warehouse inventory

5. Extra Engineering Improvements

If time permits, I would also add:

Database unique constraint on SKU
Index on SKU and warehouse_id
created_at / updated_at fields
Structured logging
Unit tests for the API endpoint
Authentication / rate limiting