# QGIS-Desktop-on-AWS

A cloud-based GIS solution that deploys QGIS desktop application with PostGIS database using Amazon AppStream 2.0, providing high-performance geospatial analysis capabilities without client-side setup.

## Architecture Overview

This solution combines:
- **Amazon AppStream 2.0** - Streams QGIS desktop application to users' browsers
- **Amazon RDS PostgreSQL with PostGIS** - Managed geospatial database
- **Amazon S3** - Stores application packages and assets
- **AWS Lambda** - Generates streaming URLs for user access

## Key Features

- **Zero Client Setup** - Access QGIS through web browser
- **High Performance** - Direct connection between QGIS and PostGIS database
- **Scalable** - Support for up to 20 concurrent sessions (configurable)
- **Secure** - VPC-based deployment with encrypted storage
- **Sample Data** - Optional Ookla internet speed dataset for testing

## Components

### Infrastructure Resources

- **RDS PostGIS Database**
  - PostgreSQL engine with PostGIS extensions
  - Encrypted storage with configurable size (default: 100GB)
  - Instance type: `db.m6g.xlarge` (configurable)
  - Read-only user for application access

- **AppStream 2.0 Fleet**
  - Windows Server 2019 platform
  - Elastic fleet type for cost optimization
  - Instance type: `stream.standard.medium`
  - VPC deployment with security groups

- **VHD Builder EC2 Instance**
  - Temporary `t3.2xlarge` instance
  - Builds QGIS application package
  - Auto-terminates after completion

### Security Features

- **Encrypted Storage** - All EBS volumes and RDS storage encrypted
- **VPC Isolation** - Resources deployed in private subnets
- **Security Groups** - Restrictive network access controls
- **Secrets Manager** - Database credentials stored securely
- **IAM Roles** - Least privilege access policies

## Deployment Parameters

### VHD Builder Configuration
- `VHDBucketName` - S3 bucket for application assets
- `VHDBuilderEC2AmiId` - Windows Server 2019 AMI

### AppStream 2.0 Configuration
- `ApplicationName` - Application display name (default: QGIS)
- `IconURL` - Application icon URL
- `AS2VPC` - Target VPC for deployment
- `AS2Subnet1/AS2Subnet2` - Subnets for fleet deployment
- `MaxConcurrentSessions` - Maximum concurrent users (default: 20)

### Database Configuration
- `DBInstanceType` - RDS instance type (default: db.m6g.xlarge)
- `DBAllocatedStorage` - Storage size in GB (default: 100)
- `DBMasterUsername` - Database admin username
- `DBMasterUserPassword` - Database admin password
- `InstallExampleData` - Install Ookla dataset (default: true)

### User Configuration
- `StreamingUserName` - Default streaming user (default: test-user)
- `ValidityDuration` - Streaming URL validity in seconds (default: 7200)

## Deployment Process

1. **Infrastructure Setup**
   - Creates RDS PostGIS database
   - Sets up VPC security groups
   - Creates S3 bucket for assets

2. **Application Building**
   - Launches VHD builder EC2 instance
   - Downloads and installs QGIS LTR
   - Configures PostGIS extensions
   - Creates application VHD package
   - Uploads assets to S3

3. **AppStream Configuration**
   - Creates AppStream app block
   - Configures application settings
   - Sets up fleet and stack
   - Associates components

4. **Access Setup**
   - Generates streaming URL via Lambda
   - Provides database connection details

## Outputs

- **StreamingURL** - Direct access URL to QGIS application
- **ReadOnlyUserNameForRDS** - Database username for QGIS connections
- **ReadOnlyUserPasswordForRDS** - Database password (change after deployment)

## Usage

1. Deploy the CloudFormation template
2. Wait for deployment completion (~2 hours)
3. Access QGIS using the provided streaming URL
4. Connect to PostGIS database using the read-only credentials
5. Explore the sample Ookla dataset (if enabled)

## Cost Optimization

- **Elastic Fleet** - Instances scale based on demand
- **Auto-termination** - VHD builder terminates after completion
- **Encrypted Storage** - GP2 storage type for cost efficiency
- **Session Limits** - Configurable concurrent session limits

## Security Best Practices

- Change default read-only database password after deployment
- Review and customize security group rules as needed
- Monitor CloudWatch logs for access patterns
- Regularly update AMI and application versions

## Prerequisites

- AWS account with appropriate permissions
- VPC with at least 2 subnets in different AZs
- Outbound internet access from subnets to S3
- Unique S3 bucket name for VHD storage

## Step-by-Step Deployment Guide

### 1. Prepare Your Environment

1. **Verify Prerequisites**
   - Ensure you have an AWS account with administrative permissions
   - Identify or create a VPC with at least 2 subnets in different Availability Zones
   - Confirm subnets have outbound internet access (NAT Gateway or Internet Gateway)
   - Choose a unique S3 bucket name for VHD storage

2. **Gather Required Information**
   - VPC ID
   - Subnet IDs (2 subnets in different AZs)
   - Desired database master password (8-128 characters, no /, `, or @ symbols)

### 2. Deploy the CloudFormation Template

1. **Access AWS Console**
   - Sign in to the AWS Management Console
   - Navigate to the CloudFormation service
   - Select your desired AWS region

2. **Create Stack**
   - Click "Create stack" → "With new resources (standard)"
   - Choose "Upload a template file"
   - Select the `qgis-template.yaml` file
   - Click "Next"

3. **Configure Parameters**
   - **Stack name**: Enter a descriptive name (e.g., "qgis-appstream-stack")
   - **VHD Builder Configuration**:
     - `VHDBucketName`: Enter your unique S3 bucket name
     - `VHDBuilderEC2AmiId`: Keep default (Windows Server 2019)
   - **AppStream 2.0 Configuration**:
     - `ApplicationName`: Keep default "QGIS" or customize
     - `IconURL`: Keep default or provide custom icon URL
     - `AS2VPC`: Select your target VPC
     - `AS2Subnet1`: Select first subnet
     - `AS2Subnet2`: Select second subnet (different AZ)
     - `MaxConcurrentSessions`: Set desired limit (default: 20)
   - **Streaming User Configuration**:
     - `StreamingUserName`: Keep default "test-user" or customize
     - `ValidityDuration`: Keep default 7200 seconds (2 hours)
   - **RDS PostGIS Configuration**:
     - `DBInstanceType`: Keep default `db.m6g.xlarge` or adjust
     - `DBAllocatedStorage`: Keep default 100 GB or adjust
     - `DBMasterUsername`: Keep default "postgres" or customize
     - `DBMasterUserPassword`: Enter secure password
     - `InstallExampleData`: Keep "true" for sample data
   - Click "Next"

4. **Configure Stack Options**
   - Add tags if desired (optional)
   - Configure advanced options if needed (optional)
   - Click "Next"

5. **Review and Deploy**
   - Review all parameters
   - Check "I acknowledge that AWS CloudFormation might create IAM resources"
   - Click "Create stack"

### 3. Monitor Deployment Progress

1. **Track Stack Creation**
   - Monitor the "Events" tab for progress updates
   - Deployment typically takes 90-120 minutes
   - Key milestones:
     - RDS database creation (~15 minutes)
     - VHD Builder EC2 instance launch and QGIS installation (~60-90 minutes)
     - AppStream 2.0 fleet and stack creation (~15 minutes)

2. **Troubleshoot if Needed**
   - Check CloudWatch logs if any resources fail
   - Verify VPC and subnet configurations
   - Ensure S3 bucket name is globally unique

### 4. Access Your Deployment

1. **Retrieve Outputs**
   - Go to the "Outputs" tab of your CloudFormation stack
   - Copy the `StreamingURL` value
   - Note the `ReadOnlyUserNameForRDS` and `ReadOnlyUserPasswordForRDS`

2. **Test QGIS Access**
   - Open the streaming URL in a web browser
   - Wait for QGIS to load in the browser
   - Test basic functionality

3. **Connect to PostGIS Database**
   - In QGIS, create a new PostGIS connection
   - Use the read-only credentials from the outputs
   - Database host will be the RDS endpoint (visible in RDS console)
   - Port: 5432
   - Database: postgres

### 5. Post-Deployment Configuration

1. **Security Hardening**
   - Change the default read-only database password
   - Review and customize security group rules
   - Set up CloudWatch monitoring and alerts

2. **User Management**
   - Configure additional AppStream 2.0 users if needed
   - Set up user access policies
   - Configure session recording if required

3. **Data Management**
   - Load your geospatial datasets into PostGIS
   - Configure backup strategies for RDS
   - Set up S3 storage connectors if needed

### 6. Cleanup (Optional)

To avoid ongoing charges:
1. Delete the CloudFormation stack
2. Verify all resources are removed
3. Check for any remaining S3 objects or snapshots
