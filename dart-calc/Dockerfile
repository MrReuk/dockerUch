FROM dart:3.3-sdk AS build
WORKDIR /app
COPY calc.dart .
RUN dart compile exe calc.dart -o calc

FROM alpine:3.19
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY --from=build /app/calc .
CMD ["./calc"]