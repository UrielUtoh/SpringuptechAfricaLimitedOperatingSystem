# SpringOS - Tax Service Ecosystem

A microservices platform for tax calculation and filing with Nigerian PAYE integration.

## Architecture

### Services

#### Tax Service (Go + DDD)
- **Domain Layer**: Taxpayer, TaxAssessment, TaxReturn entities
- **Application Layer**: CalculateTax, FileReturn business logic
- **Infrastructure**: PostgreSQL repositories, gRPC server
- **Features**: Nigerian PAYE tax calculation, FIRS integration

#### API Gateway (Go + Swagger)
- REST to gRPC routing
- Tax endpoints: `/tax/calculate`, `/tax/file`
- Auth stubs: `/auth/signup`, `/auth/signin`
- Swagger UI: `/swagger/index.html`
- Health check: `/health`

#### Mock FIRS Service (Go)
- Simulates Nigerian Federal Inland Revenue Service API
- TIN validation: `POST /firs/validate`
- Tax return filing: `POST /firs/file`
- For local development and testing

#### WhatsApp Webhook Adapter (Go)
- Conversational tax calculation via WhatsApp
- Multi-step flow: TIN → Name → Income → Deductions → Calculate
- Ready for Meta WhatsApp Cloud API integration
- Webhook: `POST /webhook`

### Infrastructure
- PostgreSQL for persistence
- Redis for caching and OTP
- Kafka for event streaming
- Docker Compose for orchestration

## Quick Start

### Prerequisites
- Docker and Docker Compose
- Go 1.21+ (for local development)
- Protocol Buffers compiler (for regenerating stubs)

### Running the Stack

```bash
# Start all services
docker-compose up --build

# Start specific services
docker-compose up gateway tax-service mock-firs
```

### Accessing Services

- **API Gateway**: http://localhost:8080
- **Swagger UI**: http://localhost:8080/swagger/index.html
- **Tax Service** (gRPC): localhost:50051
- **Mock FIRS**: http://localhost:8090
- **WhatsApp Adapter**: http://localhost:8082
- **PostgreSQL**: localhost:5432

## API Examples

### Calculate Tax

```bash
curl -X POST http://localhost:8080/tax/calculate \
  -H "Content-Type: application/json" \
  -d '{
    "taxpayer": {
      "tin": "12345678",
      "name": "John Doe",
      "email": "john@example.com",
      "type": "INDIVIDUAL"
    },
    "gross_income": 500000000,
    "deductions": 5000000,
    "tax_year": 2024
  }'
```

### File Tax Return

```bash
curl -X POST http://localhost:8080/tax/file \
  -H "Content-Type: application/json" \
  -d '{
    "taxpayer": {
      "tin": "12345678",
      "name": "John Doe",
      "type": "INDIVIDUAL"
    },
    "assessment_id": "assessment-uuid",
    "payment_method": "bank_transfer",
    "transaction_id": "TXN-123456",
    "amount_paid": 12000000
  }'
```

## WhatsApp Integration

### Setup WhatsApp Cloud API

1. Create Meta App at https://developers.facebook.com
2. Add WhatsApp product
3. Configure webhook URL: `https://your-domain.com/webhook`
4. Set environment variables:
   - `WEBHOOK_VERIFY_TOKEN=springos-webhook-token`
   - `WHATSAPP_API_TOKEN=your-api-token`
   - `WHATSAPP_PHONE_NUMBER_ID=your-phone-id`

### Testing Locally

```bash
curl -X POST http://localhost:8082/webhook \
  -H "Content-Type: application/json" \
  -d '{
    "object": "whatsapp_business_account",
    "entry": [{
      "changes": [{
        "value": {
          "messages": [{
            "from": "2348012345678",
            "type": "text",
            "text": {"body": "start"}
          }]
        }
      }]
    }]
  }'
```

## Protocol Buffers

### Generating Stubs

```bash
# Linux/Mac
./scripts/generate-proto.sh

# Windows
.\scripts\generate-proto.ps1
```

This generates:
- **Go**: `pb/go/tax.pb.go`
- **C#**: `pb/csharp/Tax.cs`
- **Python**: `pb/python/tax_pb2.py`

## Database Schema

The Tax Service uses PostgreSQL with the following tables:
- `taxpayers`: Taxpayer information
- `tax_assessments`: Tax calculations
- `tax_returns`: Filed returns

Schema auto-applied on service startup.

## Development

### Service Structure

```
services/go/
├── tax/                    # Tax Service (DDD)
│   ├── cmd/                # Entry point
│   ├── internal/
│   │   ├── domain/         # Entities, value objects
│   │   ├── app/            # Application services
│   │   └── infra/          # Infrastructure (repos, gRPC)
│   └── Dockerfile
├── mock-firs/              # Mock FIRS API
├── whatsapp-adapter/       # WhatsApp integration
gateway/                    # API Gateway
proto/                      # Protocol Buffer definitions
```

## Roadmap

- [x] Tax Service with DDD
- [x] Mock FIRS API
- [x] API Gateway with Swagger
- [x] WhatsApp Adapter
- [ ] Envoy for advanced gRPC-Web
- [ ] Authentication & API keys
- [ ] Event sourcing for tax data
- [ ] Real FIRS API integration

## License

MIT