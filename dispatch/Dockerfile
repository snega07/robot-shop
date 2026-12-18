FROM golang:1.24-bookworm AS build

WORKDIR /src

COPY . .

RUN go mod download \
    && CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /dispatch .

FROM debian:12-slim

WORKDIR /

COPY --from=build /dispatch /dispatch

ENTRYPOINT ["/dispatch"]
