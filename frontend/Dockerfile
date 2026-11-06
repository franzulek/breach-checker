FROM nginx:alpine
LABEL autor="Tycjan Frankowski" data="2026-11-06"
RUN apk add --no-cache curl    
COPY . /usr/share/nginx/ 
RUN date > /usr/share/nginx/html/build.txt
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]