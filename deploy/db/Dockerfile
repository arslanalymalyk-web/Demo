# PostgreSQL 16 with PostGIS, plus the openssl tool the backup scripts use. The pgvector extension is optional and is not required yet.
FROM postgis/postgis:18-3.7@sha256:5444531ee802df86c55f9c9b36f95b1c56b99768278c48105e9e927fe8359a7a
RUN apt-get update && apt-get install -y --no-install-recommends openssl && rm -rf /var/lib/apt/lists/*
