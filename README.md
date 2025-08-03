# OpenMusic API v1

OpenMusic API adalah REST API untuk aplikasi pemutar musik sederhana yang dikembangkan menggunakan Node.js dengan framework Hapi.js dan PostgreSQL sebagai database.

## Fitur

- **Album Management**: Create, Read, Update, Delete album
- **Song Management**: Create, Read, Update, Delete lagu
- **Data Validation**: Validasi input menggunakan Joi
- **Error Handling**: Penanganan error yang konsisten
- **Database Integration**: PostgreSQL dengan migration support
- **Search Feature**: Pencarian lagu berdasarkan title dan performer

## Instalasi

1. Clone repository ini
2. Install dependencies:
   ```bash
   npm install
   ```

3. Setup environment variables dengan membuat file `.env`:
   ```
   HOST=localhost
   PORT=5000
   PGUSER=your_db_user
   PGPASSWORD=your_db_password
   PGDATABASE=openmusic
   PGHOST=localhost
   PGPORT=5432
   ```

4. Setup database PostgreSQL dan jalankan migration:
   ```bash
   npm run migrate up
   ```

5. Jalankan aplikasi:
   ```bash
   npm start
   ```

## API Endpoints

### Albums
- `POST /albums` - Menambah album baru
- `GET /albums/{id}` - Mendapatkan detail album beserta daftar lagu
- `PUT /albums/{id}` - Mengubah data album
- `DELETE /albums/{id}` - Menghapus album

### Songs
- `POST /songs` - Menambah lagu baru
- `GET /songs` - Mendapatkan daftar lagu (support query parameters: title, performer)
- `GET /songs/{id}` - Mendapatkan detail lagu
- `PUT /songs/{id}` - Mengubah data lagu
- `DELETE /songs/{id}` - Menghapus lagu

## Struktur Proyek

```
src/
├── api/
│   ├── albums/
│   │   ├── handler.js
│   │   ├── index.js
│   │   └── routes.js
│   └── songs/
│       ├── handler.js
│       ├── index.js
│       └── routes.js
├── exceptions/
│   ├── ClientError.js
│   ├── InvariantError.js
│   └── NotFoundError.js
├── services/
│   └── postgres/
│       ├── AlbumsService.js
│       └── SongsService.js
├── validator/
│   ├── albums/
│   │   ├── index.js
│   │   └── schema.js
│   └── songs/
│       ├── index.js
│       └── schema.js
└── server.js
```

## Teknologi yang Digunakan

- **Node.js** - Runtime environment
- **Hapi.js** - Web framework
- **PostgreSQL** - Database
- **Joi** - Data validation
- **node-pg-migrate** - Database migration
- **ESLint** - Code linting dengan Airbnb style guide

## Scripts

- `npm start` - Menjalankan aplikasi
- `npm run start-dev` - Menjalankan aplikasi dalam mode development
- `npm run migrate` - Menjalankan database migration
- `npm run lint` - Menjalankan ESLint

## Kriteria yang Dipenuhi

✅ Konfigurasi Node.js dengan scripts start
✅ Pengelolaan data album (CRUD operations)
✅ Pengelolaan data song (CRUD operations) 
✅ Data validation menggunakan Joi
✅ Error handling yang proper
✅ Database PostgreSQL dengan migration
✅ Menampilkan daftar lagu dalam detail album
✅ Query parameter untuk pencarian lagu