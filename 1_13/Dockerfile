FROM golang:1.16

WORKDIR /mydir

COPY . .

EXPOSE 8080

ENV REQUEST_ORIGIN="https://example.com"

RUN go build
RUN go test ./...

CMD ["./server"]