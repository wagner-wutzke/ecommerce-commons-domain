# E-commerce Domain Model

This module centralizes the Java domain types used by the e-commerce services. It contains DTOs for API and service data transfer, JPA entities for persistence, and immutable event records for Kafka communication. The module also contains mappers and enums; this README catalogs every DTO, entity, and event class and describes each of its fields or record components.

All `UUID` fields identify a domain object or event. `Instant` fields represent UTC timestamps. Monetary values use `BigDecimal` to avoid floating-point rounding. Enum fields use the corresponding type under `domain.enums`.

## DTOs

DTOs carry domain data between REST controllers, services, and events. They are not JPA mappings.

### `CustomerDTO`

Customer profile and its payment methods.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Customer identifier. |
| `firstName` | `String` | Customer's given name. |
| `lastName` | `String` | Customer's family name. |
| `email` | `String` | Customer's email address. |
| `customerStatus` | `CustomerStatus` | Customer account state, such as active or suspended. |
| `paymentMethods` | `List<PaymentMethodDTO>` | Payment methods associated with this customer. |
| `addressLine1` | `String` | Primary street address line. |
| `addressLine2` | `String` | Optional secondary address line. |
| `city` | `String` | City or locality. |
| `stateProvince` | `String` | State, province, or region. |
| `postalCode` | `String` | Postal or ZIP code. |
| `country` | `String` | Country name or code. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `InventoryDTO`

A stock change or inventory snapshot associated with a product and, when applicable, an order.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Inventory change identifier. |
| `productId` | `UUID` | Product whose stock is represented. |
| `orderId` | `UUID` | Related order identifier; may be absent for non-order adjustments. |
| `currentQuantity` | `int` | Stock quantity after the change. |
| `changedQuantity` | `int` | Number of units added or removed. |
| `previousQuantity` | `int` | Stock quantity before the change. |
| `changeType` | `InventoryChangeType` | Reason or direction of the inventory change. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `InvoiceDTO`

Invoice data associated with an order and customer.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Invoice identifier. |
| `orderId` | `UUID` | Order billed by this invoice. |
| `customerId` | `UUID` | Customer billed by this invoice. |
| `invoiceNumber` | `String` | Human-readable invoice number. |
| `delivered` | `boolean` | Whether the invoice document has been delivered. |
| `documentUrl` | `String` | Location of the invoice document. |
| `documentName` | `String` | Document file name. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `OrderDTO`

Order header, totals, customer/payment references, and line items.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Order identifier. |
| `customerId` | `UUID` | Customer placing the order. |
| `paymentMethodId` | `UUID` | Payment method selected for the order. |
| `orderStatus` | `OrderStatus` | Current order lifecycle state. |
| `totalAmount` | `BigDecimal` | Final amount due, including calculated components. |
| `shippingAmount` | `BigDecimal` | Shipping charge. |
| `taxAmount` | `BigDecimal` | Tax charged. |
| `discountAmount` | `BigDecimal` | Discount applied. |
| `orderAmount` | `BigDecimal` | Sum of line item amounts before shipping, tax, and discount. |
| `orderNumber` | `String` | Human-readable order reference. |
| `orderLines` | `List<OrderLineDTO>` | Items included in the order. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `OrderLineDTO`

One product and quantity within an order.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Order-line identifier. |
| `orderId` | `UUID` | Parent order identifier. |
| `productId` | `UUID` | Product identifier. |
| `quantity` | `int` | Number of units ordered. |
| `price` | `BigDecimal` | Unit price recorded for this line. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `PaymentDTO`

Payment transaction details and its relationship to an order, customer, and payment method.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Payment identifier. |
| `orderId` | `UUID` | Order being paid for. |
| `customerId` | `UUID` | Customer making the payment. |
| `paymentMethodId` | `UUID` | Stored payment method used. |
| `paymentToken` | `String` | Token used to represent payment credentials in processing. |
| `transactionId` | `String` | Identifier returned or assigned to the payment transaction. |
| `paymentStatus` | `PaymentStatus` | Current payment lifecycle state. |
| `amount` | `BigDecimal` | Amount charged. |
| `paymentMethod` | `PaymentMethod` | Payment channel, such as card, PIX, or PayPal. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `PaymentMethodDTO`

Customer payment-method data. The current model includes card fields directly, including a CVV value; treat these attributes as sensitive and do not log them.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Payment-method identifier. |
| `customerId` | `UUID` | Owner of the payment method. |
| `cardNumber` | `String` | Card number. |
| `ownerName` | `String` | Name printed on the card. |
| `expiration` | `String` | Card expiration value. |
| `cvv` | `int` | Card security code. |
| `cardName` | `String` | Display name or label for the card. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `ProductDTO`

Product catalog details used in order and inventory operations.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Product identifier. |
| `name` | `String` | Product name. |
| `description` | `String` | Product description. |
| `unitPrice` | `BigDecimal` | Price per unit. |
| `category` | `String` | Product category. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

### `ShipmentDTO`

Shipment status and carrier tracking details for an order.

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Shipment identifier. |
| `orderId` | `UUID` | Order being shipped. |
| `customerId` | `UUID` | Customer receiving the shipment. |
| `shippingStatus` | `ShipmentStatus` | Current shipment lifecycle state. |
| `trackingNumber` | `String` | Carrier tracking reference. |
| `carrier` | `String` | Shipping carrier name. |
| `trackingUrl` | `String` | Carrier tracking page URL. |
| `createdAt` | `Instant` | Creation time. |
| `modifiedAt` | `Instant` | Most recent modification time. |

## JPA entities

Entities map to tables in the database owned by the service using them. The same entity class can be used with separate service-owned databases; that does not create a shared database. `CustomerEntity.paymentMethods` and `OrderEntity.orderLines` declare `@OneToMany(mappedBy=...)` using UUID-valued fields on the child entities. Since JPA `mappedBy` normally names an entity association, verify these mappings before relying on the collection relationships or their cascade behavior.

### `CustomerEntity` — table `customers`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Customer primary key. |
| `firstName` | `String` | Given name; required. |
| `lastName` | `String` | Family name; required. |
| `email` | `String` | Required, unique email address. |
| `customerStatus` | `CustomerStatus` | Required account state, stored as an enum name. |
| `paymentMethods` | `List<PaymentMethodEntity>` | Child payment methods; cascaded and removed with the customer. |
| `addressLine1` | `String` | Required primary street address. |
| `addressLine2` | `String` | Required secondary address field in the current mapping. |
| `city` | `String` | Required city or locality. |
| `stateProvince` | `String` | Required state, province, or region. |
| `postalCode` | `String` | Required postal or ZIP code. |
| `country` | `String` | Required country value. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `InventoryEntity` — table `inventory`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Generated primary key. |
| `productId` | `UUID` | Required product identifier. |
| `orderId` | `UUID` | Related order identifier; nullable in the mapping. |
| `currentQuantity` | `int` | Required stock quantity after the change. |
| `changedQuantity` | `int` | Required number of units changed. |
| `previousQuantity` | `int` | Required stock quantity before the change. |
| `changeType` | `InventoryChangeType` | Required change reason, stored as an enum name. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `InvoiceEntity` — table `invoices`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Generated primary key. |
| `orderId` | `UUID` | Required billed order identifier. |
| `customerId` | `UUID` | Required billed customer identifier. |
| `invoiceNumber` | `String` | Required unique invoice reference. |
| `delivered` | `boolean` | Required delivery flag; defaults to `false`. |
| `documentUrl` | `String` | Document location; column length is up to 2048 characters. |
| `documentName` | `String` | Document file name; column length is up to 256 characters. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `OrderEntity` — table `orders`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Order primary key. |
| `customerId` | `UUID` | Required customer identifier. |
| `paymentMethodId` | `UUID` | Payment-method identifier; nullable in the mapping. |
| `orderStatus` | `OrderStatus` | Required order state, stored as an enum name. |
| `totalAmount` | `BigDecimal` | Total monetary amount, precision 19 and scale 2. |
| `shippingAmount` | `BigDecimal` | Shipping portion, precision 19 and scale 2. |
| `taxAmount` | `BigDecimal` | Tax portion, precision 19 and scale 2. |
| `discountAmount` | `BigDecimal` | Discount portion, precision 19 and scale 2. |
| `orderAmount` | `BigDecimal` | Order line subtotal, precision 19 and scale 2. |
| `orderNumber` | `String` | Human-readable order reference; currently not unique. |
| `orderLines` | `List<OrderLineEntity>` | Child lines; cascaded and removed with the order. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `OrderLineEntity` — table `order_lines`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Order-line primary key. |
| `orderId` | `UUID` | Required parent order identifier. |
| `productId` | `UUID` | Required product identifier. |
| `quantity` | `int` | Required number of units. |
| `price` | `BigDecimal` | Required unit price, precision 10 and scale 2. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `PaymentEntity` — table `payments`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Generated primary key. |
| `orderId` | `UUID` | Required order identifier. |
| `customerId` | `UUID` | Required customer identifier. |
| `paymentMethodId` | `UUID` | Required payment-method identifier. |
| `paymentToken` | `String` | Required token used for payment processing. |
| `transactionId` | `String` | External or internal transaction reference. |
| `amount` | `BigDecimal` | Required charge amount, precision 19 and scale 2. |
| `paymentMethod` | `PaymentMethod` | Required channel, stored as an enum name. |
| `paymentStatus` | `PaymentStatus` | Required payment state, stored as an enum name. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `PaymentMethodEntity` — table `payment_methods`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Payment-method primary key. |
| `customerId` | `UUID` | Required owning customer identifier. |
| `cardNumber` | `String` | Required card number. |
| `ownerName` | `String` | Required cardholder name. |
| `expiration` | `String` | Required expiration value. |
| `cvv` | `int` | Required security code; database column length is 3. |
| `cardName` | `String` | Required display label. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `ProductEntity` — table `products`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Generated primary key. |
| `name` | `String` | Required product name. |
| `description` | `String` | Required product description. |
| `unitPrice` | `BigDecimal` | Required unit price, precision 19 and scale 2. |
| `category` | `String` | Required product category. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

### `ShipmentEntity` — table `shipments`

| Attribute | Type | Description |
| --- | --- | --- |
| `id` | `UUID` | Generated primary key. |
| `orderId` | `UUID` | Required order identifier. |
| `customerId` | `UUID` | Required recipient customer identifier. |
| `shippingStatus` | `ShipmentStatus` | Required shipment state, stored as an enum name. |
| `trackingNumber` | `String` | Required unique carrier tracking reference. |
| `carrier` | `String` | Required carrier name. |
| `trackingUrl` | `String` | Required tracking page URL; column length is up to 2048 characters. |
| `createdAt` | `Instant` | Audited creation time; not updatable. |
| `modifiedAt` | `Instant` | Audited last modification time. |

## Events

Events are Java records, so their listed components are constructor parameters and immutable record accessors. `eventId` identifies an individual event, `transactionId` correlates it with a business workflow, `createdAt` records the event time, and `origin` identifies the producing service.

### `CustomerReplicationRequested`

Requests that the customer service provide or replicate customer data.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Workflow or request correlation identifier. |
| `customerDTO` | `CustomerDTO` | Customer identifier and any supplied customer data. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `CustomerReplicationCompleted`

Reports successful customer data replication.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Workflow or request correlation identifier. |
| `customerDTO` | `CustomerDTO` | Replicated customer data. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `CustomerReplicationFailed`

Reports that customer data replication failed.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Workflow or request correlation identifier. |
| `customerDTO` | `CustomerDTO` | Customer involved in the failed request. |
| `reason` | `String` | Failure explanation. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `PaymentMethodReplicationCompleted`

Reports successful replication of a customer's payment method.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Workflow or request correlation identifier. |
| `paymentMethodDTO` | `PaymentMethodDTO` | Replicated payment-method data. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `PaymentMethodReplicationFailed`

Reports that payment-method replication failed.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Workflow or request correlation identifier. |
| `paymentMethodDTO` | `PaymentMethodDTO` | Payment method involved in the failed request. |
| `reason` | `String` | Failure explanation. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `OrderCreated`

Signals that an order was created and can enter downstream processing.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Created order and its lines. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `InventoryCompleted`

Reports successful inventory processing for an order.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order whose inventory step completed. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `InventoryFailed`

Reports an inventory processing failure.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order whose inventory step failed. |
| `reason` | `String` | Failure explanation. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `PaymentCompleted`

Reports successful payment processing for an order.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order associated with the payment. |
| `paymentDTO` | `PaymentDTO` | Payment result and transaction details. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `PaymentFailed`

Reports a payment failure and can trigger inventory compensation.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order whose payment failed. |
| `reason` | `String` | Failure explanation. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `InvoiceCompleted`

Reports successful invoice processing for an order.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `ordetDTO` | `OrderDTO` | Order associated with the invoice. The source record component is spelled `ordetDTO`. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `InvoiceFailed`

Reports an invoice processing failure.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `ordetDTO` | `OrderDTO` | Order whose invoice processing failed. The source record component is spelled `ordetDTO`. |
| `createdAt` | `Instant` | Event creation time. |
| `reason` | `String` | Failure explanation. |
| `origin` | `String` | Producing service name. |

### `ShipmentCompleted`

Reports successful shipment processing for an order.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order associated with the shipment. |
| `shipmentDTO` | `ShipmentDTO` | Shipment details and tracking information. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |

### `ShipmentFailed`

Reports a shipment processing failure and can trigger compensation.

| Component | Type | Description |
| --- | --- | --- |
| `eventId` | `UUID` | Unique event identifier. |
| `transactionId` | `String` | Order workflow correlation identifier. |
| `orderDTO` | `OrderDTO` | Order whose shipment processing failed. |
| `reason` | `String` | Failure explanation. |
| `createdAt` | `Instant` | Event creation time. |
| `origin` | `String` | Producing service name. |
