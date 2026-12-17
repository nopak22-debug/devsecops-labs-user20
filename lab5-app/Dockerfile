FROM node:24-slim AS ____
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=____
COPY index.js ./
 
FROM gcr.io/distroless/nodejs24-debian12:nonroot
WORKDIR /app
COPY --from=____ /app /app
USER 65532:65532
EXPOSE 3000
CMD ["index.js"]
