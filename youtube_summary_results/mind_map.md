# Docker Overview

- What is Docker?
  - Definition: Tool for streamlined application development, building, and management
  - Benefits: Enhances speed and consistency
  - Mechanism: Containers
    - Description: Self-contained software packages
    - Contents: Application, libraries, and frameworks
    - Ensures uniform operation across diverse environments (local, cloud)
    - Facilitates easy portability between systems

- How Docker Works
  - Architecture: Client-server
    - Docker Daemon: Handles core services (creating/running containers), responds to client commands
    - Docker Client: Issues commands
    - Docker Engine: Manages the entire interaction
  - Central Components
    - Docker Images
      - Description: Read-only template derived from a Dockerfile
      - Contents: Precise instructions for building a container
      - Structure: Layered, with a writable layer added dynamically upon instantiation
    - Docker Registries
      - Description: Repositories for hosting and distributing images
      - Example: Docker Hub
      - Operations: `push` (for storage), `pull` (for deployment)

- Typical Docker Workflow
  - Steps:
    - Define application environment in a Dockerfile
    - Build a Docker image
    - Launch self-contained containers from that image
  - Essential Commands:
    - `docker run`: Create and start a new container (e.g., `docker run Jenkins`)
    - `docker start`: Activate an existing container (e.g., `docker start tenderNapier`)
    - `docker ps -a`: View all containers, including those in a "created" state
  - Outcome: Efficient management and deployment by pulling customized images and creating containers

- Docker Adoption and Impact
  - Drivers: Efficiency and consistency
  - Major Company Adopters:
    - Spotify, Yelp, eBay, Facebook, Expedia
    - Expedia Example: Utilizes over 9,000 Docker containers on AWS, significantly accelerating application building and deployment
  - Future Projections:
    - Over 50% adoption in production environments by 2023
    - Substantial growth in the serverless container market
  - Overall Benefit: Simplifies the entire application lifecycle, from creation to management