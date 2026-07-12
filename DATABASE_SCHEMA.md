# Database Design

## USERS

```
id
name
email
password
role
department_id
```

---

## DEPARTMENTS

```
id
name
status
```

---

## CATEGORIES

```
id
name
description
```

---

## ASSETS

```
id
assetTag
name
serialNumber
categoryId
status
condition
location
cost
acquisitionDate
```

---

## ALLOCATION

```
id
assetId
employeeId
allocatedDate
expectedReturn
returned
```

---

## BOOKING

```
id
resourceId
employeeId
startTime
endTime
status
```

---

## MAINTENANCE

```
id
assetId
description
priority
status
createdDate
```

---

Relationships

Department

↓

Employee

↓

Allocation

↓

Asset

↓

Maintenance

↓

Booking