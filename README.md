# MongoDB Atlas Notes

![mongodb atlas notes overview](screenshot.png)

A beginner-friendly, hands-on course for learning MongoDB Atlas: from creating a cloud database and securely connecting an application to operating, monitoring, scaling, and protecting Atlas deployments.

## Who these notes are for

These notes are for learners who know basic computer and command-line use and want to use MongoDB Atlas for application development or database operations. Previous MongoDB experience is helpful, but early lessons introduce Atlas, clusters, documents, projects, and network access from the beginning. Examples will use common drivers and tools; you do not need to use every language covered.

## What you will learn

- Understand Atlas organizations, projects, deployments, cloud regions, and cluster choices.
- Create and connect to a deployment using MongoDB Compass, `mongosh`, or an application driver.
- Work with documents, collections, CRUD operations, schema design, validation, and indexes.
- Configure database users, roles, network access, TLS, private connectivity, and encryption safely.
- Monitor database health, investigate slow queries, plan backups, restore data, and scale responsibly.
- Move data into Atlas and automate resource management through CLI, APIs, and infrastructure as code.
- Explore Atlas Search, Vector Search, Data Federation, Charts, and Stream Processing where available.
- Prepare for production with cost controls, operational checklists, troubleshooting, and a capstone.

## How to use this repository

1. Read Lessons 01–04 to understand Atlas and create a suitable learning deployment.
2. Follow the connection and security lessons before connecting an application.
3. Practice each example in a disposable project and use sample data.
4. Try exercises before reading their answers; do not use production data for experiments.
5. Verify current feature availability, prices, supported regions, and setup steps in MongoDB's official documentation. Atlas changes over time, and some capabilities depend on deployment type, cloud provider, region, and plan.

## Course status

All 38 lesson files are complete with beginner-friendly explanations, practical examples, exercises, challenges, and answer guidance. Feature availability, UI steps, supported versions, and prices can change; verify current details in the linked official MongoDB documentation before applying them to a real system.

## Lesson map

| Lesson | Topic |
| --- | --- |
| [01](lessons/01-mongodb-atlas-overview-and-cloud-databases.md) | MongoDB Atlas overview and cloud databases |
| [02](lessons/02-organizations-projects-and-access-model.md) | Organizations, projects, and access model |
| [03](lessons/03-atlas-console-and-resource-navigation.md) | Atlas console and resource navigation |
| [04](lessons/04-create-deployments-cluster-types-and-regions.md) | Create deployments, cluster types, and regions |
| [05](lessons/05-connect-with-mongodb-compass.md) | Connect with MongoDB Compass |
| [06](lessons/06-connect-with-mongosh.md) | Connect with `mongosh` |
| [07](lessons/07-database-users-roles-and-authentication.md) | Database users, roles, and authentication |
| [08](lessons/08-network-access-ip-access-lists-and-testing.md) | Network access, IP access lists, and safe testing |
| [09](lessons/09-connection-strings-tls-and-application-config.md) | Connection strings, TLS, and application configuration |
| [10](lessons/10-data-explorer-crud-and-document-basics.md) | Data Explorer, CRUD, and document basics |
| [11](lessons/11-document-modeling-and-relationships.md) | Document modeling and relationships |
| [12](lessons/12-schema-validation-and-data-quality.md) | Schema validation and data quality |
| [13](lessons/13-indexes-and-query-planning.md) | Indexes and query planning |
| [14](lessons/14-query-performance-profiler-and-explain.md) | Query performance, profiler, and explain plans |
| [15](lessons/15-monitoring-metrics-alerts-and-logs.md) | Monitoring, metrics, alerts, and logs |
| [16](lessons/16-backups-restore-and-point-in-time-recovery.md) | Backups, restore, and point-in-time recovery |
| [17](lessons/17-replica-sets-high-availability-and-failover.md) | Replica sets, high availability, and failover |
| [18](lessons/18-scaling-compute-storage-and-autoscaling.md) | Scaling compute, storage, and autoscaling |
| [19](lessons/19-sharding-and-distributed-data.md) | Sharding and distributed data |
| [20](lessons/20-atlas-security-shared-responsibility.md) | Atlas security and shared responsibility |
| [21](lessons/21-encryption-auditing-and-compliance.md) | Encryption, auditing, and compliance concepts |
| [22](lessons/22-private-endpoints-peering-and-network-security.md) | Private endpoints, peering, and network security |
| [23](lessons/23-migrate-data-to-atlas.md) | Migrate data to Atlas |
| [24](lessons/24-import-export-and-database-tools.md) | Import, export, and Database Tools |
| [25](lessons/25-atlas-cli-admin-api-and-automation.md) | Atlas CLI, Administration API, and automation |
| [26](lessons/26-infrastructure-as-code-with-terraform.md) | Infrastructure as code with Terraform |
| [27](lessons/27-nodejs-driver-and-application-integration.md) | Node.js driver and application integration |
| [28](lessons/28-python-driver-and-application-integration.md) | Python driver and application integration |
| [29](lessons/29-dotnet-and-java-driver-workflows.md) | .NET and Java driver workflows |
| [30](lessons/30-atlas-search-full-text-search.md) | Atlas Search and full-text search |
| [31](lessons/31-atlas-vector-search-and-embeddings.md) | Atlas Vector Search and embeddings |
| [32](lessons/32-atlas-data-federation-and-federated-queries.md) | Atlas Data Federation and federated queries |
| [33](lessons/33-atlas-charts-and-data-visualization.md) | Atlas Charts and data visualization |
| [34](lessons/34-atlas-stream-processing.md) | Atlas Stream Processing |
| [35](lessons/35-billing-cost-planning-and-resource-tags.md) | Billing, cost planning, and resource tags |
| [36](lessons/36-production-readiness-and-operations-checklist.md) | Production readiness and operations checklist |
| [37](lessons/37-troubleshooting-common-connection-and-query-errors.md) | Troubleshooting connection and query errors |
| [38](lessons/38-capstone-project-exercises-and-answers.md) | Capstone project, exercises, and answers |

## Safe learning practices

- Never commit Atlas passwords, API keys, private keys, or complete connection strings containing credentials.
- Create least-privilege database users and restrict network access to the narrowest practical source.
- Avoid broad IP access rules except for short-lived, disposable testing; remove temporary rules afterward.
- Use a dedicated learning project and check the current billing page before creating paid resources.
- Back up important data and test restore procedures before relying on them.
- Treat sample snippets as teaching examples; review authentication, validation, error handling, and resource costs before production use.

## Official documentation

- [MongoDB Atlas documentation](https://www.mongodb.com/docs/atlas/)
- [Atlas overview and management](https://www.mongodb.com/docs/management/)
- [Create a database deployment](https://www.mongodb.com/docs/atlas/create-database-deployment/)
- [Connect to a cluster](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)
- [Atlas security](https://www.mongodb.com/docs/atlas/security/)
- [Atlas monitoring](https://www.mongodb.com/docs/atlas/monitor-cluster/)
- [Atlas backup and restore](https://www.mongodb.com/docs/atlas/backup-restore-cluster/)
- [Atlas Search and Vector Search](https://www.mongodb.com/docs/atlas/atlas-search/)
- [Atlas CLI](https://www.mongodb.com/docs/atlas/cli/current/)
- [Atlas Terraform provider](https://www.mongodb.com/docs/atlas/terraform/)

Feature names, availability, deployment limits, UI screens, and pricing can change. Confirm current details in the official docs and your Atlas project before following environment-specific instructions.

## License

This learning material is provided under the MIT License. See [LICENSE](LICENSE).
