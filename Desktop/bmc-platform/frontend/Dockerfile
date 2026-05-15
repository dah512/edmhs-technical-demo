FROM node:20-alpine

WORKDIR /app

# For private npm packages, pass --build-arg NPM_TOKEN=<token>
ARG NPM_TOKEN=""
RUN if [ -n "$NPM_TOKEN" ]; then \
      echo "//registry.npmjs.org/:_authToken=\${NPM_TOKEN}" > ~/.npmrc; \
    fi

COPY package*.json ./
RUN npm install --prefer-offline --no-audit

# Clean up npm token from image
RUN rm -f ~/.npmrc

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]
