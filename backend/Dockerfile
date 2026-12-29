
# Stage 1: Build the Go application
FROM dhi.io/golang:1.23-alpine3.21-dev AS builder

WORKDIR /app

# Copy dependency files first for better caching
COPY go.mod go.sum ./

# Download Go dependencies
RUN go mod download

# Copy application source code
COPY . .

# Compile the application
RUN CGO_ENABLED=0 GOOS=linux go build -o devboard-backend .

# Stage 2: Minimal runtime image
FROM dhi.io/static:20230311

WORKDIR /app

# Copy compiled binary
COPY --from=builder /app/devboard-backend /app/devboard-backend

# Run the application
ENTRYPOINT ["/app/devboard-backend"]
