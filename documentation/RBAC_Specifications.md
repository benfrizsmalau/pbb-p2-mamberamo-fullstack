# Role-Based Access Control (RBAC) Specifications
## PBB-P2 Mamberamo Raya System

---

## Document Information

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 22 Oktober 2024 | System Development Team | Initial RBAC Specifications |
| 0.1 | 22 Oktober 2024 | System Development Team | Draft Version |

---

## Table of Contents

1. [Overview](#1-overview)
2. [User Role Definitions](#2-user-role-definitions)
3. [Permission Matrix](#3-permission-matrix)
4. [Access Control Implementation](#4-access-control-implementation)
5. [Workflow Authorization Rules](#5-workflow-authorization-rules)
6. [Data Access Restrictions](#6-data-access-restrictions)
7. [Security Considerations](#7-security-considerations)

---

## 1. Overview

This document defines the comprehensive Role-Based Access Control (RBAC) system for the PBB-P2 Mamberamo Raya digital platform. The RBAC system ensures that users can only access information and perform actions that are necessary for their roles, following the principle of least privilege.

### 1.1 RBAC Principles

- **Principle of Least Privilege**: Users have minimum necessary access
- **Role Hierarchy**: Higher-level roles inherit permissions from lower-level roles
- **Separation of Duties**: Critical operations require multiple users
- **Audit Trail**: All access and actions are logged for accountability

### 1.2 Authentication Framework

- **JWT-based Authentication**: JSON Web Tokens for session management
- **Multi-Factor Authentication**: Required for administrative roles
- **Session Management**: Automatic timeout and secure logout
- **Password Policies**: Complexity requirements and regular rotation

---

## 2. User Role Definitions

### 2.1 Wajib Pajak (WP) - Taxpayer

**Role Description**: External users who own or control taxable property and are obligated to pay PBB-P2.

**Primary Responsibilities**:
- View and manage personal tax information
- Pay tax bills online
- Submit service requests
- Download tax documents

**Access Level**: External/Public
**Authentication Required**: Yes (Email/Password + 2FA optional)

### 2.2 Petugas Pemungut Desa/Kelurahan - Village Tax Collector

**Role Description**: Government officials at village/kelurahan level who assist with tax collection and provide local support.

**Primary Responsibilities**:
- Monitor taxpayer compliance in their area
- Assist taxpayers with digital system usage
- Coordinate local tax collection activities
- Generate local compliance reports

**Access Level**: External Government
**Authentication Required**: Yes (Email/Password + 2FA required)

### 2.3 Administrator Pajak (Staf BP2RD) - Tax Administrator

**Role Description**: Internal BP2RD staff responsible for day-to-day tax system operations and data management.

**Primary Responsibilities**:
- Manage taxpayer and property data
- Process service requests
- Generate and manage SPPT
- Handle payment reconciliation
- Provide customer support

**Access Level**: Internal Staff
**Authentication Required**: Yes (Email/Password + 2FA required)

### 2.4 Pejabat Penilai - Tax Assessor

**Role Description**: Certified tax assessment officials responsible for determining NJOP and conducting property valuations.

**Primary Responsibilities**:
- Conduct property assessments
- Determine NJOP values
- Manage assessment data
- Generate valuation reports
- Review assessment appeals

**Access Level**: Internal Specialist
**Authentication Required**: Yes (Email/Password + 2FA required)

### 2.5 Pimpinan Daerah/Kepala BP2RD - Executive Leadership

**Role Description**: Senior government officials responsible for strategic oversight and decision-making.

**Primary Responsibilities**:
- Review system performance and revenue
- Access executive dashboards
- Approve high-level policy changes
- Generate strategic reports
- System administration oversight

**Access Level**: Executive Management
**Authentication Required**: Yes (Email/Password + 2FA required)

### 2.6 System Administrator

**Role Description**: Technical staff responsible for system maintenance, configuration, and security.

**Primary Responsibilities**:
- System configuration and maintenance
- User account management
- Security monitoring
- Database administration
- System backup and recovery

**Access Level**: System Administration
**Authentication Required**: Yes (Email/Password + Hardware Token 2FA)

---

## 3. Permission Matrix

### 3.1 Feature Access Matrix

| Feature | WP | Petugas Desa | Administrator | Pejabat Penilai | Pimpinan | Sys Admin |
|---------|----|---------------|----------------|------------------|----------|-----------|
| **Account Management** |
| View own profile | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Edit own profile | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Reset password | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Tax Information** |
| View own tax bills | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| View tax bills (others) | ❌ | 🏘️ | ✅ | ✅ | ✅ | ✅ |
| Download e-SPPT (own) | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Download e-SPPT (others) | ❌ | 🏘️ | ✅ | ✅ | ✅ | ✅ |
| **Payment Operations** |
| Make online payment | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| View payment history (own) | ✅ | ❌ | 🏘️ | ❌ | ❌ | ✅ |
| View payment history (others) | ❌ | 🏘️ | ✅ | 🏘️ | ✅ | ✅ |
| Process payment reconciliation | ❌ | ❌ | ✅ | ❌ | 📊 | ✅ |
| **Service Requests** |
| Submit service request | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |
| View own requests | ✅ | ❌ | ✅ | 🏘️ | 📊 | ✅ |
| Process service requests | ❌ | 🏘️ | ✅ | 🏘️ | ❌ | ✅ |
| Approve service requests | ❌ | ❌ | 🔧 | ✅ | ✅ | ✅ |
| **Data Management** |
| Create WP data | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Edit WP data | ❌ | ❌ | ✅ | 🏘️ | ❌ | ✅ |
| Delete WP data | ❌ | ❌ | 🔧 | ❌ | ❌ | ✅ |
| Create OP data | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Edit OP data | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ |
| Delete OP data | ❌ | ❌ | 🔧 | ❌ | ❌ | ✅ |
| **Assessment Operations** |
| Conduct property assessment | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| Update NJOP values | ❌ | ❌ | ❌ | ✅ | 📊 | ✅ |
| Review assessment appeals | ❌ | ❌ | 🏘️ | ✅ | ✅ | ✅ |
| **System Operations** |
| Generate SPPT batch | ❌ | ❌ | ✅ | ❌ | 📊 | ✅ |
| Generate reports | 🏘️ | 🏘️ | ✅ | ✅ | ✅ | ✅ |
| Access dashboard | 🏘️ | 🏘️ | ✅ | 🏘️ | ✅ | ✅ |
| Configure system settings | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Manage user accounts | ❌ | ❌ | ❌ | ❌ | 📊 | ✅ |

**Legend:**
- ✅ = Full access
- 🏘️ = Limited access (geographical or data scope restrictions)
- 🔧 = Requires additional authorization or approval
- 📊 = Read-only access to aggregated/anonymized data
- ❌ = No access

### 3.2 Detailed Permission Breakdown

#### 3.2.1 Wajib Pajak Permissions

**Personal Data Access**:
- View and edit own profile information
- View own tax assessment data
- Download own SPPT documents
- View own payment history

**Transaction Permissions**:
- Submit online payments
- Submit service requests (registration, mutation, correction)
- Track request status
- Upload supporting documents

**Restrictions**:
- Cannot access other taxpayers' data
- Cannot modify assessment values
- Cannot access system configuration

#### 3.2.2 Petugas Pemungut Desa/Kelurahan Permissions

**Geographic Scope**: Limited to their designated village/kelurahan area

**Data Access**:
- View taxpayer list within their area
- View payment status for local taxpayers
- Access basic taxpayer contact information
- Generate local compliance reports

**Support Functions**:
- Assist taxpayers with portal navigation
- Monitor local payment compliance
- Coordinate collection activities

**Restrictions**:
- Cannot modify core taxpayer data
- Cannot process financial transactions
- Cannot access assessment functions

#### 3.2.3 Administrator Pajak Permissions

**Data Management**:
- Full CRUD operations on taxpayer data
- Full CRUD operations on property data
- Manage reference data (tax rates, zones, etc.)
- Bulk data import/export capabilities

**Process Management**:
- Process all service requests
- Generate SPPT documents
- Handle payment reconciliation
- Manage tax collection workflows

**Reporting**:
- Generate operational reports
- Create compliance reports
- Export data for analysis

**Restrictions**:
- Cannot approve high-value transactions without authorization
- Cannot modify system-wide configuration
- Cannot access executive-level strategic reports

#### 3.2.4 Pejabat Penilai Permissions

**Assessment Operations**:
- Conduct property valuations
- Set and update NJOP values
- Manage market data and comparables
- Generate assessment reports

**Review Functions**:
- Review assessment appeals
- Validate assessment methodologies
- Approve assessment adjustments

**Data Access**:
- Access detailed property information
- View market transaction data
- Access geographic information system data

**Restrictions**:
- Cannot process payments
- Cannot modify taxpayer personal data
- Limited access to financial reports

#### 3.2.5 Pimpinan Daerah Permissions

**Executive Oversight**:
- Access executive dashboards
- View strategic performance metrics
- Generate high-level reports
- Review system performance

**Approval Authority**:
- Approve major policy changes
- Authorize high-value transactions
- Review and approve assessment appeals

**System Governance**:
- Monitor system usage and compliance
- Review audit logs
- Approve user access for sensitive roles

**Data Access**:
- Read-only access to aggregated data
- Cannot modify operational data
- Limited access to detailed taxpayer information

#### 3.2.6 System Administrator Permissions

**System Configuration**:
- Configure system parameters
- Manage user accounts and permissions
- Configure integration settings
- Manage security policies

**Technical Operations**:
- Database administration
- System maintenance and updates
- Backup and recovery operations
- Performance monitoring

**Security Management**:
- Monitor security events
- Manage authentication systems
- Configure access controls
- Conduct security audits

**Full System Access**:
- Complete access to all system functions
- Ability to override other permissions
- Access to system logs and audit trails

---

## 4. Access Control Implementation

### 4.1 Technical Architecture

#### 4.1.1 JWT Token Structure
```json
{
  "sub": "user_id",
  "role": "administrator_pajak",
  "permissions": [
    "wp:read",
    "wp:write",
    "op:read",
    "op:write",
    "sppt:generate"
  ],
  "scope": "village:12345",
  "iat": 1640995200,
  "exp": 1641081600,
  "iss": "pbb-mamberamo"
}
```

#### 4.1.2 Permission Checking Middleware
```typescript
// Middleware example for Next.js API routes
interface Permission {
  resource: string;
  action: string;
  scope?: string;
}

function checkPermission(user: User, permission: Permission): boolean {
  const userPermissions = getUserPermissions(user.role);
  const hasPermission = userPermissions.some(p =>
    p.resource === permission.resource &&
    p.actions.includes(permission.action)
  );

  if (permission.scope) {
    return hasPermission && user.scope === permission.scope;
  }

  return hasPermission;
}
```

### 4.2 Database Schema for RBAC

#### 4.2.1 Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  role_id UUID REFERENCES roles(id),
  nik VARCHAR(16), -- For taxpayer verification
  full_name VARCHAR(255) NOT NULL,
  phone VARCHAR(20),
  is_active BOOLEAN DEFAULT true,
  last_login TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### 4.2.2 Roles Table
```sql
CREATE TABLE roles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) UNIQUE NOT NULL,
  description TEXT,
  is_system_role BOOLEAN DEFAULT false,
  hierarchy_level INTEGER,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### 4.2.3 Permissions Table
```sql
CREATE TABLE permissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  resource VARCHAR(100) NOT NULL,
  action VARCHAR(100) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

#### 4.2.4 Role Permissions Junction Table
```sql
CREATE TABLE role_permissions (
  role_id UUID REFERENCES roles(id) ON DELETE CASCADE,
  permission_id UUID REFERENCES permissions(id) ON DELETE CASCADE,
  PRIMARY KEY (role_id, permission_id)
);
```

#### 4.2.5 User Scopes Table (for geographic restrictions)
```sql
CREATE TABLE user_scopes (
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  scope_type VARCHAR(50) NOT NULL, -- 'village', 'district', 'regency'
  scope_id VARCHAR(100) NOT NULL, -- ID of the geographic entity
  PRIMARY KEY (user_id, scope_type, scope_id)
);
```

### 4.3 Role Hierarchy Implementation

```typescript
const ROLE_HIERARCHY = {
  'system_administrator': 5,
  'pimpinan_daerah': 4,
  'pejabat_penilai': 3,
  'administrator_pajak': 2,
  'petugas_desa': 1,
  'wajib_pajak': 0
};

function canAccessResource(userRole: string, requiredRole: string): boolean {
  return ROLE_HIERARCHY[userRole] >= ROLE_HIERARCHY[requiredRole];
}
```

---

## 5. Workflow Authorization Rules

### 5.1 Multi-Level Approval Requirements

#### 5.1.1 High-Value Transaction Approvals
- **Threshold**: Tax assessments > Rp 1.000.000.000
- **Required Approvals**:
  1. Pejabat Penilai (initial assessment)
  2. Administrator Pajak (verification)
  3. Pimpinan Daerah (final approval)

#### 5.1.2 Data Modification Approvals
- **Critical Data Changes**: NJOP modifications, taxpayer status changes
- **Required Approvals**:
  1. Initiator (Administrator or Pejabat Penilai)
  2. Reviewer (different from initiator)
  3. Approver (Pimpinan Daerah for system-wide changes)

#### 5.1.3 System Configuration Changes
- **Critical Changes**: Tax rate modifications, system parameter updates
- **Required Approvals**:
  1. System Administrator (technical validation)
  2. Pimpinan Daerah (business approval)
  3. Documented change log required

### 5.2 Separation of Duties Matrix

| Operation | Initiator | Verifier | Approver | Notes |
|-----------|-----------|----------|----------|-------|
| NJOP Assessment | Pejabat Penilai | Administrator Pajak | Pimpinan Daerah | For values > threshold |
| Taxpayer Registration | Administrator Pajak | Senior Administrator | None | Standard process |
| Large Refund Processing | Administrator Pajak | Finance Team | Pimpinan Daerah | > Rp 10.000.000 |
| System Configuration | System Admin | Technical Lead | Pimpinan Daerah | All changes |
| User Account Creation | Department Head | System Admin | None | Standard roles |
| Export Sensitive Data | Requester | Data Protection Officer | System Admin | GDPR-like compliance |

---

## 6. Data Access Restrictions

### 6.1 Geographic Scope Restrictions

#### 6.1.1 Petugas Desa Access Patterns
```typescript
interface GeographicScope {
  type: 'village' | 'district' | 'regency';
  ids: string[];
}

const petugasDesaScope: GeographicScope = {
  type: 'village',
  ids: ['VILLAGE_001', 'VILLAGE_002'] // Assigned villages
};

function filterDataByScope<T extends { location_code: string }>(
  data: T[],
  userScope: GeographicScope
): T[] {
  return data.filter(item =>
    userScope.ids.some(scopeId =>
      item.location_code.startsWith(scopeId)
    )
  );
}
```

#### 6.1.2 Data Filtering Implementation
```sql
-- Example SQL query with geographic filtering
SELECT wp.*, op.*
FROM wajib_pajak wp
JOIN objek_pajak op ON wp.id = op.wajib_pajak_id
WHERE op.village_code IN (
  SELECT scope_id
  FROM user_scopes
  WHERE user_id = $1 AND scope_type = 'village'
);
```

### 6.2 Sensitive Data Protection

#### 6.2.1 Data Classification Levels
- **Public**: General tax information, procedures
- **Internal**: Operational data, user lists
- **Confidential**: Taxpayer personal data, financial information
- **Restricted**: System configuration, security settings

#### 6.2.2 Access Controls by Data Classification
```typescript
const DATA_CLASSIFICATION_RULES = {
  'public': ['wajib_pajak', 'petugas_desa', 'administrator_pajak', 'pejabat_penilai', 'pimpinan_daerah', 'system_admin'],
  'internal': ['petugas_desa', 'administrator_pajak', 'pejabat_penilai', 'pimpinan_daerah', 'system_admin'],
  'confidential': ['administrator_pajak', 'pejabat_penilai', 'pimpinan_daerah', 'system_admin'],
  'restricted': ['pimpinan_daerah', 'system_admin']
};

function canAccessDataClass(userRole: string, dataClass: string): boolean {
  return DATA_CLASSIFICATION_RULES[dataClass].includes(userRole);
}
```

### 6.3 Audit Trail Requirements

#### 6.3.1 Event Types to Log
- User authentication (login, logout, failed attempts)
- Data access (view, edit, delete operations)
- Configuration changes
- Approval workflow steps
- Export operations
- Permission changes

#### 6.3.2 Audit Log Schema
```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  action VARCHAR(100) NOT NULL,
  resource_type VARCHAR(100) NOT NULL,
  resource_id VARCHAR(100),
  old_values JSONB,
  new_values JSONB,
  ip_address INET,
  user_agent TEXT,
  timestamp TIMESTAMP DEFAULT NOW(),
  session_id VARCHAR(255)
);

CREATE INDEX idx_audit_logs_user_timestamp ON audit_logs(user_id, timestamp);
CREATE INDEX idx_audit_logs_action_resource ON audit_logs(action, resource_type);
```

---

## 7. Security Considerations

### 7.1 Authentication Security

#### 7.1.1 Password Policies
- Minimum 12 characters
- Must include uppercase, lowercase, numbers, and special characters
- Password history: prevent reuse of last 12 passwords
- Account lockout after 5 failed attempts (15-minute cooldown)
- Password expiration every 90 days

#### 7.1.2 Multi-Factor Authentication
- **Required Roles**: All internal users (Petugas Desa and above)
- **Methods**:
  - SMS OTP
  - Email verification
  - Authenticator app (TOTP)
  - Hardware token (System Administrator)

#### 7.1.3 Session Management
- Session timeout: 30 minutes of inactivity
- Maximum session duration: 8 hours
- Concurrent session limits: 3 per user
- Secure logout: invalidate all sessions

### 7.2 Authorization Security

#### 7.2.1 Permission Validation
```typescript
// Defensive programming example
function secureDataAccess(user: User, resource: string, action: string): Promise<boolean> {
  // 1. Verify user is active
  if (!user.is_active) {
    throw new Error('Account is disabled');
  }

  // 2. Check session validity
  if (!isSessionValid(user.session_id)) {
    throw new Error('Session expired');
  }

  // 3. Verify role-based permissions
  if (!hasPermission(user.role, resource, action)) {
    await logSecurityEvent(user.id, 'UNAUTHORIZED_ACCESS', { resource, action });
    return false;
  }

  // 4. Apply geographic scope restrictions
  if (user.geographic_scope) {
    return checkGeographicAccess(user, resource);
  }

  return true;
}
```

#### 7.2.2 Rate Limiting
- API rate limits: 100 requests per minute per user
- Authentication endpoints: 5 attempts per minute
- Data export requests: 10 per hour per user
- Configuration changes: 5 per hour per administrator

### 7.3 Data Protection

#### 7.3.1 Encryption Requirements
- **In Transit**: TLS 1.3 for all communications
- **At Rest**: AES-256 encryption for sensitive data
- **Field-level Encryption**: Taxpayer personal information
- **Key Management**: Hardware Security Module (HSM) for production

#### 7.3.2 Data Masking
```typescript
// Example of data masking for logs
function maskSensitiveData(data: any): any {
  const sensitiveFields = ['nik', 'email', 'phone', 'bank_account'];

  return Object.keys(data).reduce((masked, key) => {
    if (sensitiveFields.includes(key)) {
      masked[key] = maskValue(data[key]);
    } else {
      masked[key] = data[key];
    }
    return masked;
  }, {});
}

function maskValue(value: string): string {
  if (value.length <= 4) return '****';
  return value.substring(0, 2) + '****' + value.substring(value.length - 2);
}
```

### 7.4 Monitoring and Alerting

#### 7.4.1 Security Events to Monitor
- Multiple failed login attempts
- Access from unusual locations
- Privilege escalation attempts
- Bulk data exports
- Configuration changes
- Permission modifications

#### 7.4.2 Alert Thresholds
- 5 failed logins: Alert user
- 10 failed logins: Lock account, alert administrator
- Access from new country: Require additional verification
- Bulk export > 1000 records: Require approval
- Configuration changes: Immediate alert to system admin

---

## 8. Implementation Checklist

### 8.1 Development Phase
- [ ] Implement user authentication system
- [ ] Create role-based middleware
- [ ] Design database schema for RBAC
- [ ] Implement permission checking logic
- [ ] Create user management interface
- [ ] Develop audit logging system

### 8.2 Testing Phase
- [ ] Unit tests for permission logic
- [ ] Integration tests for authentication flow
- [ ] Security penetration testing
- [ ] Access control testing
- [ ] Performance testing for permission checks
- [ ] User acceptance testing for each role

### 8.3 Deployment Phase
- [ ] Configure production authentication
- [ ] Set up monitoring and alerting
- [ ] Initialize user accounts and roles
- [ ] Configure security policies
- [ ] Test data migration with permissions
- [ ] Documentation and training materials

### 8.4 Maintenance Phase
- [ ] Regular security audits
- [ ] Permission review and cleanup
- [ ] Monitor access patterns
- [ ] Update role definitions as needed
- [ ] Backup and recovery procedures
- [ ] Incident response procedures

---

## 9. Conclusion

This RBAC specification provides a comprehensive framework for managing access control in the PBB-P2 Mamberamo Raya system. The implementation of these controls will ensure:

1. **Security**: Proper segregation of duties and least privilege access
2. **Compliance**: Adherence to Indonesian data protection regulations
3. **Auditability**: Complete logging of all system access and actions
4. **Scalability**: Flexible role management for future requirements
5. **Usability**: Clear permission structure for different user types

The RBAC system must be reviewed regularly and updated as business requirements change and new security threats emerge. Regular audits and user access reviews should be conducted to maintain the integrity of the access control system.

---

**Document Status**: Final - Ready for Implementation
**Next Steps**: Technical Implementation Planning
**Approval Required**: System Architecture Team, Security Team, BP2RD Management