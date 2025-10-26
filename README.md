# Lenses Community Edition - Multi-Kafka Setup

This Docker Compose configuration deploys Lenses HQ with two Kafka clusters using fast-data-dev.

## Components

### Lenses HQ
- **URL**: http://localhost:9991
- **Credentials**: admin / admin (you may need to edit hash - see https://docs.lenses.io/latest/deployment/configuration/authentication/admin-account)
- **Database**: PostgreSQL 15

### Kafka Cluster 1
- **Kafka Broker**: localhost:9092 (internal: kafka-cluster-1:9092)
- **Schema Registry**: http://localhost:8081
- **Kafka Connect**: http://localhost:8083
- **Lenses Agent**: lenses-agent-1

### Kafka Cluster 2
- **Kafka Broker**: localhost:9093 (internal: kafka-cluster-2:9092)
- **Schema Registry**: http://localhost:8091
- **Kafka Connect**: http://localhost:8093
- **Lenses Agent**: lenses-agent-2

## Files in this Setup

- `docker-compose.yml` - Main orchestration file
- `hq-config.yaml` - Lenses HQ configuration
- `agent-lenses.conf` - Agent database configuration (shared by both agents)
- `agent-1-provisioning.yaml` - Agent 1 connection details for Kafka Cluster 1
- `agent-2-provisioning.yaml` - Agent 2 connection details for Kafka Cluster 2
- `.env.template` - Template for environment variables (agent keys)

## Setup Instructions

### 1. Prepare Configuration Files

All configuration files should be in the same directory as `docker-compose.yml`:

```bash
# List of required files:
ls -1
docker-compose.yml
hq-config.yaml
agent-lenses.conf
agent-1-provisioning.yaml
agent-2-provisioning.yaml
.env.template
```

### 2. Start Lenses HQ (without agents first)

```bash
# Start only HQ, Postgres, and the Kafka clusters
docker-compose up -d
```

Wait for services to be healthy (may take 60-90 seconds):
```bash
docker-compose ps
```

### 3. Access Lenses HQ

Open your browser to http://localhost:9991 and login with:
- Username: `admin`
- Password: `admin`

### 4. Create Environments in HQ

Create two environments (one for each Kafka cluster):

**Option A: Using the Web UI**
1. Navigate to **Environments** → **New Environment**
2. Create first environment:
   - Name: `kafka-cluster-1`
   - Display Name: `Kafka Cluster 1`
   - Tier: `development`
3. Copy the **Agent Key** shown after creation. Paste it in the provision.yaml
4. Repeat for second environment:
   - Name: `kafka-cluster-2`
   - Display Name: `Kafka Cluster 2`
   - Tier: `development`
5. Copy the **Agent Key** for the second environment

**Option B: Using the CLI** (if you have lenses CLI installed)
```bash
# Create environment for cluster 1
lenses environments create --name kafka-cluster-1 --tier development

# Create environment for cluster 2
lenses environments create --name kafka-cluster-2 --tier development
```

### 5. Configure Agent Keys

Copy the template and add your agent keys:

```bash
cp .env.template .env
```

Edit `.env` and replace the placeholder values with your actual agent keys:

```env
AGENT_KEY_CLUSTER_1=your-actual-agent-key-from-hq-for-cluster-1
AGENT_KEY_CLUSTER_2=your-actual-agent-key-from-hq-for-cluster-2
```

### 6. Start the Agents

```bash
docker-compose up -d lenses-agent-1 lenses-agent-2
```

### 7. Verify Connection

Check that agents are connected in the Lenses HQ UI:
1. Go to http://localhost:9991
2. Navigate to **Environments**
3. Both environments should show as "Connected" with green status

Check logs if needed:
```bash
docker-compose logs -f lenses-agent-1
docker-compose logs -f lenses-agent-2
```

## Full Deployment

Once you have your agent keys configured in `.env`, you can start everything at once:

```bash
# Start all services
docker-compose up -d
```

## Accessing Services

- **Lenses HQ**: http://localhost:9991 (admin/admin)
- **Kafka Cluster 1**:
  - Landoop UI: http://localhost:3030
  - Schema Registry: http://localhost:8081
  - Kafka Connect: http://localhost:8083
- **Kafka Cluster 2**:
  - Landoop UI: http://localhost:3031
  - Schema Registry: http://localhost:8091
  - Kafka Connect: http://localhost:8093

## Useful Commands

```bash
# View logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f lenses-hq
docker-compose logs -f lenses-agent-1

# Check service status
docker-compose ps

# Stop all services
docker-compose down

# Stop and remove volumes (⚠️ deletes all data)
docker-compose down -v

# Restart a specific service
docker-compose restart lenses-agent-1
```

## System Requirements

- Docker Engine 20.10+
- Docker Compose 2.0+
- At least 6GB RAM allocated to Docker
- At least 20GB disk space

## Troubleshooting

### Agents not connecting
1. Verify agent keys are correct in `.env`
2. Check agent logs: `docker-compose logs lenses-agent-1`
3. Ensure Lenses HQ is running: `docker-compose ps lenses-hq`
4. Check network connectivity between containers

### Kafka not starting
1. Ensure sufficient memory allocated to Docker (6GB minimum)
2. Check logs: `docker-compose logs kafka-cluster-1`
3. Wait for services to fully initialize (can take 60-90 seconds)

### Cannot access Lenses HQ
1. Verify HQ is running: `docker-compose ps lenses-hq`
2. Check HQ logs: `docker-compose logs lenses-hq`
3. Ensure port 9991 is not in use by another service

### Database issues
1. Check Postgres logs: `docker-compose logs postgres`
2. Verify database is healthy: `docker-compose ps postgres`
3. Reset database (⚠️ deletes all data):
   ```bash
   docker-compose down -v
   docker-compose up -d postgres
   ```

## Security Notes

⚠️ **This is a development setup!**

For production:
1. Change the default admin password in the HQ config
2. Use proper authentication (LDAP, SAML, OIDC)
3. Enable TLS/SSL for all connections
4. Use secrets management for agent keys
5. Configure proper network security
6. Set up monitoring and alerting

## License

By using this setup, you accept the [Lenses EULA](https://lenses.io/eula/).

## Support

- Documentation: https://docs.lenses.io
- Community: https://lenses.io/community
- Issues: https://github.com/lensesio/lenses-docker/issues
