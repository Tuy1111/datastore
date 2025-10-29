# Virtual DataStore UI Test Examples

## 🎯 Quick Copy Examples cho giao diện

### 1. **Store Name**
```
ecommerce-store
```

### 2. **Entity Name**
```
Product
```

### 3. **Entity JSON** (cho Product)
```json
{
  "name": {"type": "string", "nullable": false},
  "price": {"type": "bigdecimal", "nullable": false},
  "description": {"type": "string", "nullable": true},
  "category": {"type": "string", "nullable": true},
  "inStock": {"type": "boolean", "nullable": false},
  "quantity": {"type": "integer", "nullable": false}
}
```

### 4. **Aggregate Entities** (comma separated)
```
Order,Customer
```

### 5. **Join Key** (common field)
```
customerId
```

### 6. **Select Mapping JSON** (alias -> Entity.field)
```json
{
  "orderNumber": "Order.orderNumber",
  "totalAmount": "Order.totalAmount",
  "status": "Order.status",
  "customerName": "Customer.firstName",
  "customerEmail": "Customer.email",
  "customerCity": "Customer.city"
}
```

### 7. **Filters JSON** (Entity.field -> value)
```json
{
  "Order.status": "COMPLETED",
  "Customer.city": "New York"
}
```

---

## 📋 Test Scenarios

### **Scenario 1: Tạo Store và Entity cơ bản**
1. **Store name**: `ecommerce-store`
2. **Entity name**: `Product`
3. **Entity JSON**:
```json
{
  "name": {"type": "string", "nullable": false},
  "price": {"type": "bigdecimal", "nullable": false},
  "description": {"type": "string", "nullable": true},
  "category": {"type": "string", "nullable": true},
  "inStock": {"type": "boolean", "nullable": false},
  "quantity": {"type": "integer", "nullable": false}
}
```

### **Scenario 2: Aggregation Order + Customer**
1. **Aggregate entities**: `Order,Customer`
2. **Join key**: `customerId`
3. **Select mapping JSON**:
```json
{
  "orderNumber": "Order.orderNumber",
  "totalAmount": "Order.totalAmount",
  "status": "Order.status",
  "customerName": "Customer.firstName",
  "customerEmail": "Customer.email",
  "customerCity": "Customer.city"
}
```
4. **Filters JSON**:
```json
{
  "Order.status": "COMPLETED"
}
```

### **Scenario 3: Filter theo thành phố**
1. **Aggregate entities**: `Order,Customer`
2. **Join key**: `customerId`
3. **Select mapping JSON**:
```json
{
  "orderNumber": "Order.orderNumber",
  "totalAmount": "Order.totalAmount",
  "customerName": "Customer.firstName",
  "customerCity": "Customer.city"
}
```
4. **Filters JSON**:
```json
{
  "Customer.city": "New York"
}
```

---

## 🚀 Sample Data để test

### **Products**
```json
[
  {
    "name": "iPhone 15 Pro",
    "price": "999.99",
    "description": "Latest iPhone with advanced camera system",
    "category": "Electronics",
    "inStock": true,
    "quantity": 50
  },
  {
    "name": "Samsung Galaxy S24",
    "price": "899.99",
    "description": "Premium Android smartphone",
    "category": "Electronics",
    "inStock": true,
    "quantity": 30
  },
  {
    "name": "MacBook Pro M3",
    "price": "1999.99",
    "description": "Professional laptop for developers",
    "category": "Computers",
    "inStock": true,
    "quantity": 15
  }
]
```

### **Customers**
```json
[
  {
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "+1-555-0123",
    "city": "New York",
    "country": "USA"
  },
  {
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "phone": "+1-555-0124",
    "city": "Los Angeles",
    "country": "USA"
  }
]
```

### **Orders**
```json
[
  {
    "orderNumber": "ORD-001",
    "customerId": "customer-1",
    "orderDate": "2024-01-15T10:30:00",
    "totalAmount": "1299.99",
    "status": "COMPLETED",
    "notes": "Express delivery"
  },
  {
    "orderNumber": "ORD-002",
    "customerId": "customer-2",
    "orderDate": "2024-01-16T14:20:00",
    "totalAmount": "699.99",
    "status": "PENDING",
    "notes": "Standard delivery"
  }
]
```

---

## 💡 Tips sử dụng

1. **Copy từng phần**: Copy từng JSON block vào đúng field
2. **Test từng bước**: Tạo store → Register entity → Create data → Aggregate
3. **Kiểm tra format**: Đảm bảo JSON đúng format (dấu ngoặc, dấu phẩy)
4. **Test với data nhỏ**: Bắt đầu với 2-3 records để test
5. **Thử các filter khác nhau**: Test với nhiều điều kiện filter

---

## 🔧 Troubleshooting

- **JSON lỗi**: Kiểm tra dấu ngoặc và dấu phẩy
- **Join không hoạt động**: Đảm bảo join key tồn tại trong cả 2 entity
- **Filter không có kết quả**: Kiểm tra giá trị filter có đúng với data không
- **Entity không tìm thấy**: Đảm bảo đã register entity definition trước
