I had a simple frontend website (blog) that I have built with Astro before. For now it doesn't have backend or database setup. My initial idea was to make database for the blog entries, but decided to scratch the idea, because the blog entries are made with markdown files. It might be beneficial at some point still to store the md files to db, but for now I decided to do something simpler.

I followed https://docs.astro.build/en/recipes/docker/ to start with, and got the site running from a Dockerfile. This is already useful, because when I change computers from work/home I only need Docker installed to try, develop and show the site.

Dockerfile:

FROM node:lts

WORKDIR /app
COPY package*.json ./

RUN npm install
COPY . .

EXPOSE 4321

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]

I then added a docker-compose.yaml so the site starts with one command. It maps port 4321 and bind-mounts the source folder so edits show up without rebuilding. 

Next I added an Nginx container as a reverse proxy in front of the Astro container, following the approach from the course exercises. The Nginx config forwards requests from port 8000 to web:4321.

docker-compose.yaml:

services:
  web:
    build: .
    ports:
      - 4321:4321
    volumes:
      - .:/app
      - /app/node_modules


  nginx:
    image: nginx
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web
    ports:
      - 8000:80


Next, I would like to test about adding a self-hosted comments service in its own container. Comments could be stored in a volume so they survive restarts. Nginx would route the comments container and everything else to the blogs. This is a case where Nginx could be useful for this site, and of course would be something new to do that I haven't done before.