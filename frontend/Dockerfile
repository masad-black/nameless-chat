# --- stage 1 ---
# Base Image
FROM node:24-alpine

WORKDIR /frontend-app

# --- stage 2 ---
COPY . ./

RUN npm install

CMD ["npm", "run", "dev"]

EXPOSE 3000
