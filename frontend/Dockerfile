FROM node:26-slim@sha256:a4efc90226635fd02bc899aef20884ba9ecf4c7cd4934c4f574b354bb23cd2cd
WORKDIR /opt/app
COPY package*.json ./
RUN npm clean-install --ignore-scripts
COPY . .
ENTRYPOINT ["npm", "run"]
