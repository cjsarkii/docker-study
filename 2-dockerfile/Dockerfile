FROM golang:latest

WORKDIR /app

COPY go.mod ./
COPY main.go ./

RUN go build -o server main.go

EXPOSE 8888

CMD [ "./server" ]