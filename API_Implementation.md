Part 3: API Implementation (Java Backend Version)

Endpoint
GET /api/companies/{companyId}/alerts/low-stock

Assumptions
Recent sales activity = sales in last 30 days
Threshold by product type:
Electronics = 20
Grocery = 50
Default = 10
Product may exist in multiple warehouses
Days until stockout = current_stock / avg_daily_sales
Return primary supplier details


Spring Boot Controller
@RestController
@RequestMapping("/api/companies")
public class AlertController {

    @Autowired
    private AlertService alertService;

    @GetMapping("/{companyId}/alerts/low-stock")
    public ResponseEntity<Map<String, Object>> getLowStockAlerts(
            @PathVariable Long companyId) {

        List<Map<String, Object>> alerts =
                alertService.getLowStockAlerts(companyId);

        Map<String, Object> response = new HashMap<>();
        response.put("alerts", alerts);
        response.put("total_alerts", alerts.size());

        return ResponseEntity.ok(response);
    }
}



Service Layer
@Service
public class AlertService {

    public List<Map<String, Object>> getLowStockAlerts(Long companyId) {

        List<Map<String, Object>> alerts = new ArrayList<>();

        // Example data (normally fetched from DB)
        List<ProductStock> rows = List.of(
            new ProductStock(
                123L, "Widget A", "WID-001",
                "electronics",
                456L, "Main Warehouse",
                5, 0.4,
                789L, "Supplier Corp",
                "orders@supplier.com"
            )
        );

        for (ProductStock row : rows) {

            if (row.getAvgDailySales() <= 0)
                continue;

            int threshold = getThreshold(row.getProductType());

            if (row.getCurrentStock() < threshold) {

                long daysUntilStockout =
                    Math.round(row.getCurrentStock() /
                    row.getAvgDailySales());

                Map<String, Object> supplier =
                        new HashMap<>();
                supplier.put("id",
                        row.getSupplierId());
                supplier.put("name",
                        row.getSupplierName());
                supplier.put("contact_email",
                        row.getSupplierEmail());

                Map<String, Object> alert =
                        new HashMap<>();

                alert.put("product_id",
                        row.getProductId());
                alert.put("product_name",
                        row.getProductName());
                alert.put("sku",
                        row.getSku());
                alert.put("warehouse_id",
                        row.getWarehouseId());
                alert.put("warehouse_name",
                        row.getWarehouseName());
                alert.put("current_stock",
                        row.getCurrentStock());
                alert.put("threshold",
                        threshold);
                alert.put("days_until_stockout",
                        daysUntilStockout);
                alert.put("supplier",
                        supplier);

                alerts.add(alert);
            }
        }

        return alerts;
    }

    private int getThreshold(String type) {
        switch (type.toLowerCase()) {
            case "electronics":
                return 20;
            case "grocery":
                return 50;
            default:
                return 10;
        }
    }
}



Sample Response
{
  "alerts": [
    {
      "product_id": 123,
      "product_name": "Widget A",
      "sku": "WID-001",
      "warehouse_id": 456,
      "warehouse_name": "Main Warehouse",
      "current_stock": 5,
      "threshold": 20,
      "days_until_stockout": 12,
      "supplier": {
        "id": 789,
        "name": "Supplier Corp",
        "contact_email": "orders@supplier.com"
      }
    }
  ],
  "total_alerts": 1
}


Edge Cases Handled
No recent sales → no alert
Zero avg sales → skip divide by zero
Unknown type → default threshold
Multiple warehouses handled separately
No data → empty list
Missing supplier → null allowed
Database Query (Real Production)

Would use JOIN on:

companies
warehouses
inventory
products
sales
suppliers