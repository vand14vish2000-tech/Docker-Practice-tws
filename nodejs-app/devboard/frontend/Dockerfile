# --- stage 1 start -----

# Get base image 
FROM node:22-alpine AS builder 

# Working directory 
WORKDIR /app

#get all code  in 
COPY . .

# Install Dependancies --> download the depandies in /node_modules 
RUN npm install --legacy-peer-deps

#frontend build --> stores data in /dist
RUN npm run build 



# ---- stage 1 end -----

# ---- Stage 2 start ----


# Get base image 
FROM dhi.io/node:26 AS runner 

#Working directory 
WORKDIR /app

# Get all the code and depandies 

COPY --from=builder /app/dist ./dist

COPY --from=builder /app/node_modules ./node_modules

COPY vite.preview.config.js ./vite.config.js 


#run the app 
CMD ["node", "./node_modules/.bin/vite", "preview", "--host","0.0.0.0", "--port", "4173"]
