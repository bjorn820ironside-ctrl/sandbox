FROM golang:1.27-alpine@sha256:d200d2dd76b03a99b52651fd1325aff7dcd35422c35c01bac56571b0507f3deb AS builder

WORKDIR /build

ENV CGO_ENABLED=0 \
    GOTOOLCHAIN=local

COPY go.mod go.sum ./
RUN go mod download && go mod verify

COPY . .

RUN go build -mod=readonly -trimpath \
    -ldflags="-s" -o /build/backend ./cmd/api


FROM scratch

COPY --from=builder /build/backend /srv/backend/backend

WORKDIR /srv/backend

USER 65532:65532

EXPOSE 8081

CMD ["./backend"]