# Use a imagem oficial do Nginx
FROM nginx:alpine

# Remova a configuração padrão do Nginx
RUN rm /etc/nginx/conf.d/default.conf

# Copie o seu arquivo de configuração customizado para o lugar certo
COPY nginx.conf /etc/nginx/conf.d

