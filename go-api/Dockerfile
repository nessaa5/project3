#build
FROM golang:1.22 AS build
WORKDIR /src
COPY . .
RUN go mod download
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/go-api .

#runtime
FROM alpine:3.20 AS runtime
WORKDIR /app
COPY --from=build /app/go-api .
EXPOSE 9090
ENTRYPOINT ["/app/go-api"]
