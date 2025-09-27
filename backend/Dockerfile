# Imagem base do Node
FROM node:lts-alpine

# Define o diretório de trabalho
WORKDIR /usr/src/app

# Copia os arquivos de definição de dependências
COPY package*.json ./

# Instala as dependências
RUN npm install

# Copia o restante do código da aplicação
COPY . .

# Expõe a porta que a API irá rodar
EXPOSE 3000

# Comando para iniciar a aplicação em modo de desenvolvimento (watch mode)
CMD ["npm", "run", "start:dev"]
