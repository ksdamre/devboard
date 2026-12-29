# Single-stage: build and run the Go binary from the same golang image.
FROM dhi.io/golang:1-alpine AS builder

WORKDIR /app

# Download deps first for better layer caching.
COPY go.mod go.sum ./
RUN go mod download

# Build the binary.
COPY . .
RUN CGO_ENABLED=0 go build -o devboard-backend .

#stage 2
FROM dhi.io/golang:1.alpine

WORKDIR /app

#copy the compiled binary from  the builder stage
COPY --from=builder /app/devboard-backend/ /devboard-backend

#Ensure binary is executable
RUN chmod +x ./devboard-backend

#DHI image runs as nonroot by default
USER nonroot

EXPOSE 8080

ENTRYPOINT ["./devboard-backend"]
