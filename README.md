# CSEcicd

A Node.js Express application for DevOps CI/CD implementation.

## Description

This project demonstrates a complete CI/CD pipeline setup with Docker containerization, including Express.js server, Docker, and Docker Compose configuration.

## Prerequisites

- Node.js 22+ or Docker
- npm (Node Package Manager)
- Docker and Docker Compose (optional, for containerization)

## Installation

### Using Node.js

1. Clone the repository:
```bash
git clone https://github.com/manas-j5/CSEcicd.git
cd CSEcicd
```

2. Install dependencies:
```bash
npm install
```

3. Start the application:
```bash
node index.js
```

The server will be available at `http://localhost:3000`

### Using Docker

1. Build the Docker image:
```bash
docker build -t csecicd .
```

2. Run the container:
```bash
docker run -p 3000:3000 csecicd
```

### Using Docker Compose

1. Start the services:
```bash
docker-compose up
```

The server will be available at `http://localhost:3000`

## Project Structure

```
.
├── index.js              # Main application file
├── package.json          # Project dependencies
├── package-lock.json     # Lock file for dependencies
├── Dockerfile            # Docker configuration
├── docker-compose.yml    # Docker Compose configuration
├── .gitignore            # Git ignore file
├── README.md             # This file
└── LICENSE               # License file
```

## API Endpoints

- `GET /` - Returns "Hello World!"

## Technologies Used

- **Express.js** - Web framework
- **Node.js** - Runtime environment
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## Development

### Hot Reload with Docker Compose

The `docker-compose.yml` is configured with volumes for live reloading during development.

```bash
docker-compose up
```

Any changes to the code will automatically trigger a restart.

## Testing

```bash
npm test
```

## License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## Author

- **Manas Swaroop** - [GitHub Profile](https://github.com/manas-j5)

## Contributing

Feel free to submit issues and enhancement requests!

## Support

For support, open an issue on the GitHub repository.
