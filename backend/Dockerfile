# Override GO_IMAGE for local builds without a dhi.io login (see .env.example).
ARG GO_IMAGE=golang:1.27.5-alpine

FROM ${GO_IMAGE} AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -o /devboard-backend .

FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app

COPY --from=builder /devboard-backend /app/devboard-backend

EXPOSE 8080

USER 65532:65532

ENTRYPOINT ["/app/devboard-backend"]