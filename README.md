# Exercise-7-Advanced-NoSQL-Query-Operators
# Advanced NoSQL Query Operators with Node-RED and MongoDB

## Overview
This laboratory exercise demonstrates the use of advanced MongoDB NoSQL query operators inside Node-RED. The exercise focuses on filtering data using comparison and logical operators, performing atomic updates, and efficiently managing JSON arrays within MongoDB documents.

The system simulates an IoT edge gateway environment where sensor devices continuously transmit telemetry data to a MongoDB database.

---

# Objective
- Construct advanced NoSQL queries using MongoDB operators in Node-RED
- Apply comparison and logical query operators
- Perform atomic database updates
- Manipulate complex JSON arrays directly in MongoDB
- Improve database efficiency and network performance in IoT systems

---

# Software and Tools
- Node-RED
- MongoDB
- MongoDB4 Node for Node-RED
- JavaScript Function Nodes

---

# Step 1: Baseline Data Initialization

## Baseline Device Document
The following JSON document was inserted into the `smart_campus` database under the `devices` collection.

```json
{
  "device_id": "GATEWAY_01",
  "battery": 85,
  "status": "active",
  "sensors_attached": [
    "temperature",
    "humidity",
    "soil_moisture"
  ],
  "active_warnings": [
    {
      "code": 102,
      "severity": "low"
    },
    {
      "code": 505,
      "severity": "critical"
    }
  ],
  "transmission_count": 100
}
```

## Procedure
1. Created an Inject node in Node-RED
2. Configured payload type as JSON
3. Inserted the baseline document
4. Connected the Inject node to a MongoDB4 node using the `insertOne` operation
5. Executed the flow to store the document into MongoDB

---

# Step 2: Comparison and Logical Operators

## 2.1 Comparison Operators

The following query searches for:
- Battery greater than or equal to 20
- Battery less than 90
- Status not equal to `"maintenance"`

### Function Node Code
```javascript
msg.payload = {
    "battery": { "$gte": 20, "$lt": 90 },
    "status": { "$ne": "maintenance" }
};
return msg;
```

## Operators Used
- `$gte` → Greater than or equal
- `$lt` → Less than
- `$ne` → Not equal

---

## 2.2 Logical and Array Inclusion Operators

The following query searches for:
- Devices with battery less than or equal to 15
OR
- Devices containing `"soil_moisture"` or `"co2"` in the sensor array
AND
- Device status must be `"active"`

### Function Node Code
```javascript
msg.payload = {
    "$or": [
        { "battery": { "$lte": 15 } },
        { "sensors_attached": { "$in": ["soil_moisture", "co2"] } }
    ],
    "$and": [
        { "status": "active" }
    ]
};
return msg;
```

## Operators Used
- `$or` → Logical OR
- `$and` → Logical AND
- `$in` → Match values inside arrays
- `$lte` → Less than or equal

---

# Step 3: Atomic Field Modifiers

## Updating and Incrementing Data

This operation simulates a new telemetry transmission from the gateway.

The database:
- Sets battery value to `82`
- Increments transmission count by `1`

### Function Node Code
```javascript
var filter = { "device_id": "GATEWAY_01" };

var update = {
    "$set": { "battery": 82 },
    "$inc": { "transmission_count": 1 }
};

msg.payload = [filter, update];
return msg;
```

## Operators Used
- `$set` → Assign exact value
- `$inc` → Increment numeric value atomically

## Result
```json
"transmission_count": 101
```

---

# Step 4: Complex Array Manipulation

## 4.1 Pushing and Popping Array Elements

This operation:
- Adds `"light_level"` sensor into the array
- Removes the first sensor from the array

### Function Node Code
```javascript
var filter = { "device_id": "GATEWAY_01" };

var update = {
    "$push": { "sensors_attached": "light_level" },
    "$pop": { "sensors_attached": -1 }
};

msg.payload = [filter, update];
return msg;
```

## Operators Used
- `$push` → Add item into array
- `$pop` → Remove first or last array element

---

## 4.2 Smart Array Addition and Removal

This operation:
- Adds `"light_level"` only if it does not already exist
- Removes warning object with code `102`

### Function Node Code
```javascript
var filter = { "device_id": "GATEWAY_01" };

var update = {
    "$addToSet": { "sensors_attached": "light_level" },
    "$pull": { "active_warnings": { "code": 102 } }
};

msg.payload = [filter, update];
return msg;
```

## Operators Used
- `$addToSet` → Add unique element only
- `$pull` → Remove matching array element

---

## 4.3 Querying Object Arrays using `$elemMatch`

This query searches for:
- Warning code greater than `500`
- Severity equal to `"critical"`

### Function Node Code
```javascript
msg.payload = {
    "active_warnings": {
        "$elemMatch": {
            "code": { "$gt": 500 },
            "severity": "critical"
        }
    }
};

return msg;
```

## Operators Used
- `$elemMatch` → Match objects inside arrays
- `$gt` → Greater than

---

# Discussion and Architectural Analysis

## Question 1: The `$inc` vs `$set` Paradigm

Using `$inc` is architecturally safer because the increment operation occurs directly inside the MongoDB database atomically. This prevents race conditions when multiple devices or users attempt to update the same field simultaneously.

If Node-RED first retrieves the document, increments the value in JavaScript, and writes it back using `$set`, two different processes may read the same old value before either update occurs. This can cause incorrect counts and data inconsistency.

By using `$inc`, MongoDB guarantees that each increment operation is processed safely and accurately even during concurrent updates.

---

## Question 2: Efficient Payload Management

Using native MongoDB array operators such as `$addToSet` and `$pull` significantly reduces network bandwidth because only the modified portion of the array is transmitted between Node-RED and MongoDB.

Without these operators, the middleware would need to:
1. Download the entire array
2. Modify it locally in JavaScript
3. Upload the complete updated array back to MongoDB

This increases TCP/IP payload size, consumes more bandwidth, and creates unnecessary processing overhead.

Using database-side array manipulation is more efficient, faster, and scalable for IoT systems where devices continuously transmit data and updates.
