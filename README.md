# Airbnb Booking System - Final Year Project

## Overview

This is a distributed, event-driven **Airbnb-like booking platform** built with Spring Boot. It demonstrates real-world concepts like CQRS (Command Query Responsibility Segregation), the Saga pattern for distributed transactions, Redis-based caching, and Kafka change data capture (CDC).

The system handles concurrent bookings with optimistic locking, maintains consistency across services, and implements resilience patterns to handle failures gracefully.

---

## Key Features

### 1. **Booking Management**
- Users can search for properties, check availability, and create bookings
- Bookings progress through states: PENDING → CONFIRMED → CANCELLED
- Check-in/check-out dates with automatic validation
- Idempotent requests using idempotency keys (prevent duplicate bookings)

### 2. **Concurrency Control**
- **Redis-based distributed locks** prevent double-booking
- Lock acquisition before checking availability
- Automatic lock release after saga completion or failure
- Configurable lock TTLs (time-to-live)

### 3. **Event-Driven Architecture**
- **Saga pattern** with compensating transactions
- Events: BOOKING_CREATED → BOOKING_CONFIRM_REQUESTED → BOOKING_CONFIRMED
- Automatic rollback if availability changes during saga
- Failed events go to a Dead Letter Queue (DLQ) for manual replay

### 4. **Change Data Capture (CDC)**
- Debezium captures changes from MySQL
- Pushes to Kafka topics for real-time sync
- Redis cache updated automatically from CDC events
- Supports airbnbs, availabilities, and bookings

### 5. **CQRS Pattern**
- **Write model**: PostgreSQL database for transactional integrity
- **Read model**: Redis cache for fast, consistent reads
- Eventual consistency between write and read sides

### 6. **Resilience & Monitoring**
- Retry logic with exponential backoff
- Dead Letter Queue for failed saga events
- DLQ monitoring scheduled every 60 seconds
- Manual replay capability for failed events

---

## Project Structure

```
src/main/java/com/example/AirbnbDemo/
├── controllers/                    # REST API endpoints
│   ├── AirbnbController.java
│   ├── BookingController.java
│   ├── AvailabilityController.java
│   ├── UserController.java
│   ├── DeadLetterQueueController.java
│   └── TestController.java
├── services/                       # Business logic
│   ├── AirbnbService.java
│   ├── BookingService.java
│   ├── AvailabilityService.java
│   ├── UserService.java
│   ├── IdempotencyService.java
│   ├── DeadLetterQueueService.java
│   └── handlers/                   # Event handlers
│       ├── BookingEventHandler.java
│       └── AvailabilityEventHandler.java
├── models/                         # Entity classes
│   ├── User.java
│   ├── Airbnb.java
│   ├── Booking.java
│   ├── Availability.java
│   └── readModels/                # Read model for caching
│       ├── BookingReadModel.java
│       └── AvailabilityReadModel.java
├── repository/
│   ├── writes/                     # JPA repositories (database)
│   └── reads/                      # Redis repositories
├── saga/                           # Event orchestration
│   ├── SagaEvent.java
│   ├── SagaEventPublisher.java
│   ├── SagaEventConsumer.java
│   ├── SagaEventProcessor.java
│   └── RetryableSagaProcessor.java
├── cdc/                            # Change Data Capture consumers
│   ├── AirbnbCDCConsumer.java
│   ├── AvailabilityCDCConsumer.java
│   └── BookingCDCConsumer.java
├── dlq/                            # Dead Letter Queue handling
│   ├── DeadLetterEvent.java
│   └── DeadLetterEventPublisher.java
├── configurations/                 # Spring configurations
│   ├── KafkaConfig.java
│   └── RedisConfig.java
├── mapper/                         # Entity-to-DTO mappers
└── dtos/                           # Data Transfer Objects
```

---

## How It Works

### Booking Flow (Happy Path)

```
1. User submits CreateBookingDTO
   ↓
2. BookingService.createBooking()
   - Acquire lock (Redis): "lock:availability:{airbnbId}:{checkInDate}:{checkOutDate}"
   - Check availability in database
   - Create booking with PENDING status
   - Lock is NOT released yet
   ↓
3. SagaEventPublisher sends "BOOKING_CONFIRM_REQUESTED"
   ↓
4. Kafka → SagaEventConsumer → RetryableSagaProcessor
   ↓
5. BookingEventHandler.handleBookingConfirmRequest()
   - Update booking status to CONFIRMED
   - Publish "BOOKING_CONFIRMED"
   ↓
6. AvailabilityEventHandler.handleBookingConfirmed()
   - Update availability table (mark dates as booked)
   - Release the lock
   ↓
7. Booking confirmed ✓
```

### Lock Release Strategy

- **Success**: Lock released by AvailabilityEventHandler after DB update
- **Availability conflict**: Lock released by AvailabilityEventHandler during compensation
- **Any failure**: Lock released in catch block or expires via TTL (5 minutes)

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Framework** | Spring Boot 3 | REST API, dependency injection |
| **Database** | MySQL | Persistent storage (write model) |
| **Cache** | Redis | Read model, distributed locks |
| **Message Queue** | Kafka | Event streaming, CDC |
| **CDC** | Debezium | Real-time database change capture |
| **Lock Strategy** | Redis SET NX | Distributed locks |
| **Validation** | Jakarta Validation | Input validation |
| **ORM** | JPA/Hibernate | Database mapping |
| **Logging** | SLF4J + Logback | Application logging |
| **Testing** | JUnit 5, Mockito | Unit & concurrency tests |

---

## API Endpoints

### Users
- `POST /api/user` - Create user
- `GET /api/user/{id}` - Get user by ID
- `GET /api/user/email?email=...` - Get user by email
- `GET /api/user` - Get all users
- `PUT /api/user/{id}` - Update user
- `DELETE /api/user/{id}` - Delete user

### Airbnbs
- `POST /api/airbnb` - Create airbnb
- `GET /api/airbnb/{id}` - Get airbnb by ID
- `GET /api/airbnb` - Get all airbnbs
- `PUT /api/airbnb/{id}` - Update airbnb
- `DELETE /api/airbnb/{id}` - Delete airbnb

### Availability
- `POST /api/availability` - Create availability slot
- `GET /api/availability/airbnb?airbnbId=...` - Check availability

### Bookings
- `POST /api/booking` - Create booking (with lock & saga)
- `GET /api/booking/{id}` - Get booking by ID
- `GET /api/booking` - Get all bookings
- `PUT /api/booking` - Update booking status
- `GET /api/booking/user?userId=...` - Get user's bookings
- `GET /api/booking/airbnb?airbnbId=...` - Get airbnb's bookings

### Dead Letter Queue
- `GET /api/dlq/size` - Check DLQ size
- `GET /api/dlq/events` - List failed events
- `POST /api/dlq/replay/one` - Replay one event
- `POST /api/dlq/replay/all` - Replay all events
- `DELETE /api/dlq/clear` - Clear DLQ

---

## Configuration

### application.properties

```properties
# Database
spring.datasource.url=jdbc:mysql://localhost:3306/airbnbspringdemo
spring.datasource.username=root
spring.datasource.password=root@123

# Redis
spring.data.redis.host=localhost
spring.data.redis.port=6379

# Kafka
spring.kafka.bootstrap-servers=localhost:9094

# Booking locks
booking.lock.ttl-minutes=5              # Lock expires after 5 minutes
booking.lock.update-ttl-seconds=10      # Update lock expires after 10 seconds

# Saga retry
saga.retry.max-attempts=3               # Retry failed events 3 times
saga.retry.delay-ms=1000                # Start with 1s delay, exponential backoff

server.port=3000
```

---

## Setup & Installation

### Prerequisites
- Java 17+
- MySQL 8.0+
- Redis 6+
- Kafka & Zookeeper
- Debezium (for CDC)

### Step 1: Database Setup

```sql
CREATE DATABASE airbnbspringdemo;
USE airbnbspringdemo;

-- Tables auto-created by Hibernate (set spring.jpa.hibernate.ddl-auto=update)
```

### Step 2: Start Services

```bash
# MySQL
mysql -u root -p

# Redis
redis-server

# Kafka (from Kafka directory)
bin/zookeeper-server-start.sh config/zookeeper.properties
bin/kafka-server-start.sh config/server.properties

# Debezium Connector
curl -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d @debezium-connector-config.json
```

### Step 3: Start Application

```bash
mvn clean install
mvn spring-boot:run
```

The app will start on `http://localhost:3000`

---

## Key Concepts Explained

### Saga Pattern

A saga is a sequence of local transactions that update different parts of the system. If one step fails, compensating transactions undo previous changes.

**Example booking saga:**
1. **Local transaction 1**: Create booking (PENDING)
2. **Local transaction 2**: Confirm booking + update availability
3. **Local transaction 3** (compensation): Cancel booking if any step fails

### Idempotency

Prevents duplicate bookings if the same request is retried multiple times. Each booking has a unique `idempotencyKey` (UUID). If a request with the same key arrives, the system recognizes it and returns the existing booking.

### Distributed Locking

Redis is used to acquire exclusive locks before checking availability:
```
Lock Key: lock:availability:{airbnbId}:{checkInDate}:{checkOutDate}
Value: {userId}
TTL: 5 minutes
```

Only ONE request can acquire the lock at a time. Others get `IllegalStateException`.

### CQRS (Read/Write Separation)

- **Write side**: Updates go to MySQL (transactional, consistent)
- **Read side**: Redis cache stores fast-to-read copies
- **Sync**: CDC from MySQL → Kafka → Redis consumers

This means reads are extremely fast, but slightly delayed from writes (eventual consistency).

---

## Testing

### Unit Tests

```bash
mvn test
```

Key test file: `BookingServiceTest.java`

Tests cover:
- Happy path booking creation
- Concurrent booking requests (only one succeeds)
- Exception handling
- Lock acquisition and release

### Example: Concurrent Booking Test

```java
@Test
void createBooking_concurrentRequests_onlyOneSucceedsDueToLock() 
        throws InterruptedException {
    // 10 threads try to book the same dates
    // Only 1 succeeds, others get IllegalStateException
    // Verifies lock prevents double-booking
}
```

---

## Error Handling

### Global Exception Handler

All exceptions are caught and converted to appropriate HTTP responses:

| Exception | HTTP Status | Reason |
|-----------|------------|--------|
| `ResourceNotFoundException` | 404 | Entity not found |
| `UserEmailAlreadyExistsException` | 409 | Duplicate email |
| `AvailabilityAlreadyExistsException` | 409 | Slot already exists |
| `IllegalStateException` | 409 | Lock not acquired |
| `MethodArgumentNotValidException` | 400 | Validation failed |
| Generic `Exception` | 500 | Unexpected error |

### Dead Letter Queue (DLQ)

When a saga event fails after all retries:
1. Event moved to DLQ
2. DLQ monitor logs a warning every 60 seconds
3. Manual intervention: Replay via API or inspect events

---

## Common Scenarios

### Scenario 1: User Books 3 Nights

```
POST /api/booking
{
  "userId": 1,
  "airbnbId": 100,
  "checkInDate": "2025-02-01",
  "checkOutDate": "2025-02-04"
}

Response: Booking created (PENDING)
Total price: 3 nights × $200 = $600
```

**Behind the scenes:**
1. Lock acquired for Feb 1-3
2. Availability checked (all free)
3. Booking saved to DB
4. Saga event published
5. Event processor updates availability
6. Lock released
7. Booking confirmed ✓

### Scenario 2: Concurrent Bookings Conflict

```
Request 1: Book Feb 1-4 (acquires lock, proceeds)
Request 2: Book Feb 2-5 (waits for lock)
Request 3: Book Feb 3-6 (waits for lock)

Outcome:
- Request 1 succeeds (lock released after confirmation)
- Request 2 proceeds, finds Feb 1-3 already booked, saga compensation triggers
- Request 3 same as Request 2
```

### Scenario 3: Saga Event Fails

```
Event: BOOKING_CONFIRMED
Handler error: Database connection lost
Retry 1: Still down, wait 1s
Retry 2: Still down, wait 2s
Retry 3: Still down, wait 4s
→ Event moved to DLQ
→ Alert logged
→ Manual intervention via POST /api/dlq/replay/one
```

---

## Monitoring & Debugging

### Logs to Watch

```bash
# Lock acquisition
Lock acquired/released: "Lock released after confirming booking 123"

# Saga events
"Processing SagaEvent In The Saga Event Processor"
"CDC synced airbnb X to Redis"

# Errors
"Saga event processing failed on attempt 2/3"
"DLQ has 5 unprocessed failed events"
```

### Redis Commands

```bash
# Check lock keys
redis-cli KEYS "lock:*"

# Check booking cache
redis-cli GET "booking:123"

# Check availability hash
redis-cli HGETALL "availability:airbnb:100"
```

### Kafka Topics

```bash
# List topics
kafka-topics --list --bootstrap-server localhost:9094

# Monitor CDC topic
kafka-console-consumer --topic airbnb.airbnbspringdemo.bookings \
  --bootstrap-server localhost:9094 --from-beginning
```

---

## Performance Characteristics

| Operation | Latency | Notes |
|-----------|---------|-------|
| Create booking (success) | ~500ms | Includes lock + DB write + saga publish |
| Get booking by ID | ~10ms | Redis cache, O(1) |
| Get all bookings | ~50ms | Redis KEYS pattern, O(n) |
| Lock acquisition | ~2ms | Redis SET NX |
| Availability check | ~5ms | Redis HGETALL |

---

## Troubleshooting

### Issue: "Failed to acquire booking lock"
**Cause**: Previous booking is still holding the lock (5-minute TTL)
**Solution**: Wait 5 minutes or manually delete the lock key from Redis

### Issue: Events stuck in DLQ
**Cause**: Database or external service is down
**Solution**: Fix underlying issue, then replay via `/api/dlq/replay/all`

### Issue: Redis cache out of sync with database
**Cause**: CDC not running or Kafka not connected
**Solution**: Restart Debezium connector and Kafka consumers

### Issue: Concurrent test fails
**Cause**: Mock not configured for all scenarios
**Solution**: Verify `mockConcurrencyControlStrategy` mock behavior in test

---

This project is for educational purposes.
