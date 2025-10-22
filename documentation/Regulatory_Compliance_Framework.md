# Regulatory Compliance Validation Framework
## PBB-P2 Mamberamo Raya System

---

## Document Information

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 22 Oktober 2024 | System Development Team | Comprehensive Regulatory Compliance Framework |
| 0.1 | 22 Oktober 2024 | System Development Team | Initial Draft |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Regulatory Foundation](#2-regulatory-foundation)
3. [Compliance Validation Rules](#3-compliance-validation-rules)
4. [Tax Calculation Validation](#4-tax-calculation-validation)
5. [Assessment Validation Framework](#5-assessment-validation-framework)
6. **[Implementation Architecture](#6-implementation-architecture)**
7. **[Configuration Management](#7-configuration-management)**
8. **[Audit and Reporting](#8-audit-and-reporting)**
9. **[Testing and Validation](#9-testing-and-validation)**
10. **[Compliance Monitoring](#10-compliance-monitoring)**

---

## 1. Overview

This document defines a comprehensive regulatory compliance validation framework for the PBB-P2 Mamberamo Raya digital system. The framework ensures that all system operations adhere to Indonesian tax regulations, particularly:

- **Undang-Undang No. 1 Tahun 2022** tentang Hubungan Keuangan antara Pemerintah Pusat dan Pemerintahan Daerah (UU HKPD)
- **Peraturan Pemerintah No. 35 Tahun 2023** tentang Ketentuan Umum Pajak Daerah dan Retribusi Daerah
- **Peraturan Menteri Keuangan No. 85 Tahun 2024** tentang Penilaian Pajak Bumi dan Bangunan Perdesaan dan Perkotaan

### 1.1 Framework Objectives

- **Prevent Non-Compliance**: Technical validation to prevent illegal operations
- **Ensure Data Integrity**: Enforce data quality and consistency with regulations
- **Facilitate Audits**: Complete audit trail for all compliance-relevant operations
- **Support Future Changes**: Flexible framework for regulatory updates
- **Educate Users**: Clear feedback for regulatory requirements

### 1.2 Validation Principles

- **Fail-Safe**: System blocks illegal operations
- **Real-Time Validation**: Checks performed during data entry and processing
- **Comprehensive Coverage**: All regulatory requirements addressed
- **Explainable Feedback**: Clear error messages for compliance violations
- **Audit-Ready**: All validation results logged for regulatory audits

---

## 2. Regulatory Foundation

### 2.1 Core Regulatory Requirements

#### 2.1.1 Tax Rate Regulations (UU HKPD Pasal 41)
```
Maximum Tax Rate: 0.5%
- System Validation: Tax rate cannot exceed 0.5%
- Hard Limit: Prevents configuration above maximum
- Alert: Notify administrators of attempted violations
```

#### 2.1.2 NJOPTKP Requirements (UU HKPD Pasal 40)
```
Minimum NJOPTKP: Rp 10,000,000
- System Validation: NJOPTKP cannot be below minimum
- Regional Adjustment: Allows higher amounts through Perda
- Implementation: Single NJOPTKP per taxpayer per year for highest value property
```

#### 2.1.3 Tax Base Determination (PP 35/2023)
```
Tax Period: Calendar year (1 January reference date)
- System Validation: All assessments based on 1 January status
- Time Rule: Changes during year effective next year
- Audit Trail: Log all property status changes with timestamps
```

#### 2.1.4 Assessment Methodology (PMK 85/2024)
```
Qualified Assessors: Only certified officials can perform NJOP assessments
- System Validation: Verify assessor certification status
- Methodology: Implement standard assessment procedures
- Documentation: Required supporting documentation for all assessments
```

### 2.2 Compliance Matrix

| Regulation | System Requirement | Validation Type | Enforcement Level |
|-----------|------------------|-----------------|-------------------|
| UU HKPD 41(1) | Max tax rate 0.5% | Configuration validation | Hard prevent |
| UU HKPD 40(3) | Min NJOPTKP Rp 10M | Configuration validation | Hard prevent |
| UU HKPD 40(4) | Single NJOPTKP per WP | Calculation validation | Auto-correct |
| PP 35/2023 | 1 January reference date | Process validation | Audit warning |
| PMK 85/2024 | Certified assessors only | Role validation | Hard prevent |
| PP 35/2023 | Tax object definition | Data validation | Prevent save |
| UU HKPD 41(1) | Progressive rates supported | Configuration | Enable feature |

---

## 3. Compliance Validation Rules

### 3.1 Configuration Validation Rules

#### 3.1.1 Tax Rate Configuration
```typescript
interface TaxRateValidation {
  maxRate: number; // 0.005 (0.5%)
  allowProgressive: boolean;
  validationLevel: 'error' | 'warning';
}

function validateTaxRateConfiguration(rate: number): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  if (rate > 0.005) {
    result.isValid = false;
    result.errors.push({
      code: 'RATE_EXCEEDS_MAXIMUM',
      message: 'Tarif pajak melebihi batas maksimal 0.5% sesuai UU HKPD Pasal 41(1)',
      regulation: 'UU_HKPD_41_1',
      suggestedValue: 0.005
    });
  }

  if (rate < 0) {
    result.isValid = false;
    result.errors.push({
      code: 'RATE_NEGATIVE',
      message: 'Tarif pajak tidak boleh negatif',
      regulation: 'SYSTEM_VALIDATION',
      suggestedValue: 0
    });
  }

  return result;
}
```

#### 3.1.2 NJOPTKP Configuration
```typescript
interface NJOPTKPValidation {
  minimumAmount: number; // 10000000 (Rp 10,000,000)
  allowOverride: boolean;
  requiresPerda: boolean;
}

function validateNJOPTKP(amount: number, perdaOverride?: boolean): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  if (amount < 10000000 && !perdaOverride) {
    result.isValid = false;
    result.errors.push({
      code: 'NJOPTKP_BELOW_MINIMUM',
      message: 'NJOPTKP di bawah batas minimum Rp 10,000,000 sesuai UU HKPD Pasal 40(3)',
      regulation: 'UU_HKPD_40_3',
      suggestedValue: 10000000
    });
  }

  if (perdaOverride && amount < 10000000) {
    result.warnings.push({
      code: 'NJOPTKP_PERDA_OVERRIDE',
      message: `NJOPTKP Rp ${amount.toLocaleString('id-ID')} di bawah minimum, dibolehkan melalui Perda`,
      regulation: 'UU_HKPD_40_3',
      requiresPerda: true
    });
  }

  return result;
}
```

### 3.2 Data Validation Rules

#### 3.2.1 Property Object Validation
```typescript
interface PropertyObject {
  id: string;
  nop: string; // Nomor Objek Pajak
  luasTanah: number; // m²
  luasBangunan?: number; // m²
  njopBumi: number;
  njopBangunan?: number;
  tahunPajak: number;
}

function validatePropertyObject(obj: PropertyObject): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Validate NOP format
  if (!/^\d{2}\.\d{2}\.\d{2}\.\d{4}-\d{4}\.\d{1}$/.test(obj.nop)) {
    result.isValid = false;
    result.errors.push({
      code: 'INVALID_NOP_FORMAT',
      message: 'Format NOP tidak valid (Format: XX.XX.XX.XXXX-XXXX.X)',
      regulation: 'DATA_FORMAT'
    });
  }

  // Validate land area (must be positive)
  if (obj.luasTanah <= 0) {
    result.isValid = false;
    result.errors.push({
      code: 'INVALID_LAND_AREA',
      message: 'Luas tanah harus lebih besar dari 0',
      regulation: 'DATA_VALIDATION'
    });
  }

  // Validate building area (if provided)
  if (obj.luasBangunan && obj.luasBangunan < 0) {
    result.isValid = false;
    result.errors.push({
      code: 'INVALID_BUILDING_AREA',
      message: 'Luas bangunan tidak boleh negatif',
      regulation: 'DATA_VALIDATION'
    });
  }

  // Validate NJOP calculations
  const expectedNJOPTanah = obj.luasTanah * 10000; // Example rate per m²
  if (Math.abs(obj.njopBumi - expectedNJOPTanah) > 1000000) {
    result.warnings.push({
      code: 'NJOP_BUMI_MISMATCH',
      message: `NJOP Bumi Rp ${obj.njopBumi.toLocaleString('id-ID')} berbeda signifikan dari perhitungan yang diharapkan`,
      regulation: 'CALCULATION_WARNING'
    });
  }

  return result;
}
```

#### 3.2.2 Taxpayer Validation
```typescript
interface Taxpayer {
  id: string;
  nik: string;
  fullName: string;
  taxpayerType: 'INDIVIDU' | 'BADAN_HUKUM';
  isActive: boolean;
}

function validateTaxpayer(taxpayer: Taxpayer): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Validate NIK format for individual taxpayers
  if (taxpayer.taxpayerType === 'INDIVIDU') {
    if (!/^\d{16}$/.test(taxpayer.nik)) {
      result.isValid = false;
      result.errors.push({
        code: 'INVALID_NIK_FORMAT',
        message: 'NIK harus 16 digit angka',
        regulation: 'DUKCAPIL_FORMAT'
      });
    }
  }

  // Validate required fields
  if (!taxpayer.fullName || taxpayer.fullName.trim().length < 3) {
    result.isValid = false;
    result.errors.push({
      code: 'INVALID_TAXPAYER_NAME',
      message: 'Nama Wajib Pajak harus diisi minimal 3 karakter',
      regulation: 'DATA_REQUIREMENT'
    });
  }

  return result;
}
```

---

## 4. Tax Calculation Validation

### 4.1 Core Calculation Engine

#### 4.1.1 Tax Formula Validation
```typescript
interface TaxCalculation {
  njop: number;
  njoptkp: number;
  tarif: number;
  pbbTerutang: number;
}

function validateTaxCalculation(calc: TaxCalculation): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Check basic formula compliance
  const expectedPBB = calc.tarif * Math.max(0, calc.njop - calc.njoptkp);
  const tolerance = 100; // Rp 100 tolerance for rounding

  if (Math.abs(calc.pbbTerutang - expectedPBB) > tolerance) {
    result.isValid = false;
    result.errors.push({
      code: 'CALCULATION_FORMULA_ERROR',
      message: `Perhitungan PBB tidak sesuai rumus: Tarif × (NJOP - NJOPTKP).
        Dihitung: Rp ${calc.pbbTerutang.toLocaleString('id-ID')},
        Diharapkan: Rp ${expectedPBB.toLocaleString('id-ID')}`,
      regulation: 'UU_HKPD_41',
      formula: 'PBB_Terutang = Tarif × (NJOP - NJOPTKP)'
    });
  }

  // Validate against regulatory limits
  if (calc.tarif > 0.005) {
    result.errors.push({
      code: 'TAX_RATE_EXCEEDED',
      message: `Tarif ${(calc.tarif * 100).toFixed(2)}% melebihi batas maksimal 0.5%`,
      regulation: 'UU_HKPD_41_1'
    });
  }

  // Validate NJOPTKP application
  if (calc.njoptkp < 10000000) {
    result.errors.push({
      code: 'NJOPTKP_TOO_LOW',
      message: `NJOPTKP Rp ${calc.njoptkp.toLocaleString('id-ID')} di bawah minimum Rp 10,000,000`,
      regulation: 'UU_HKPD_40_3'
    });
  }

  return result;
}
```

#### 4.1.2 NJOPTKP Application Logic
```typescript
interface TaxpayerProperties {
  taxpayerId: string;
  properties: Property[];
  year: number;
}

function validateNJOPTKPApplication(data: TaxpayerProperties): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Sort properties by NJOP (highest first)
  const sortedProperties = [...data.properties].sort((a, b) =>
    (b.njopBumi + (b.njopBangunan || 0)) - (a.njopBumi + (a.njopBangunan || 0))
  );

  // Check NJOPTKP application logic
  for (let i = 0; i < sortedProperties.length; i++) {
    const property = sortedProperties[i];
    const totalNJOP = property.njopBumi + (property.njopBangunan || 0);

    if (i === 0) {
      // Highest value property should get NJOPTKP
      if (property.njoptkpApplied === 0 && totalNJOP > 10000000) {
        result.warnings.push({
          code: 'NJOPTKP_NOT_APPLIED_TO_HIGHEST',
          message: `Properti dengan NJOP tertinggi (Rp ${totalNJOP.toLocaleString('id-ID')}) tidak mendapat NJOPTKP`,
          regulation: 'UU_HKPD_40_4',
          suggestion: 'Terapkan NJOPTKP ke properti dengan nilai tertinggi'
        });
      }
    } else {
      // Other properties should not get NJOPTKP
      if (property.njoptkpApplied > 0) {
        result.errors.push({
          code: 'MULTIPLE_NJOPTKP_APPLICATION',
          message: `NJOPTKP hanya boleh diterapkan sekali per Wajib Pajak per tahun untuk objek dengan nilai tertinggi`,
          regulation: 'UU_HKPD_40_4',
          propertyNop: property.nop
        });
      }
    }
  }

  return result;
}
```

### 4.2 Assessment Date Validation

#### 4.2.1 Reference Date Enforcement
```typescript
interface PropertyAssessment {
  propertyId: string;
  assessmentDate: Date;
  taxYear: number;
  landValue: number;
  buildingValue?: number;
}

function validateAssessmentDate(assessment: PropertyAssessment): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Extract reference date for tax year
  const referenceDate = new Date(`${assessment.taxYear}-01-01`);

  // Check if assessment date is close to reference date
  const diffDays = Math.abs(assessment.assessmentDate.getTime() - referenceDate.getTime()) / (1000 * 60 * 60 * 24);

  if (diffDays > 30) {
    result.warnings.push({
      code: 'ASSESSMENT_DATE偏离_REFERENCE',
      message: `Tanggal penilaian ${assessment.assessmentDate.toLocaleDateString('id-ID')} berbeda dari tanggal acuan 1 Januari ${assessment.taxYear}`,
      regulation: 'PP_35_2023',
      suggestedDate: referenceDate
    });
  }

  // Check assessment date is not in future
  if (assessment.assessmentDate > new Date()) {
    result.isValid = false;
    result.errors.push({
      code: 'FUTURE_ASSESSMENT_DATE',
      message: 'Tanggal penilaian tidak boleh di masa depan',
      regulation: 'SYSTEM_VALIDATION'
    });
  }

  // Check assessment date is for correct tax year
  if (assessment.assessmentDate.getFullYear() !== assessment.taxYear) {
    result.warnings.push({
      code: 'ASSESSMENT_YEAR_MISMATCH',
      message: `Tahun pajak ${assessment.taxYear} tidak sesuai dengan tahun penilaian ${assessment.assessmentDate.getFullYear()}`,
      regulation: 'PP_35_2023',
      suggestion: `Sesuaikan tahun pajak ke ${assessment.assessmentDate.getFullYear()}`
    });
  }

  return result;
}
```

---

## 5. Assessment Validation Framework

### 5.1 Assessor Qualification Validation

#### 5.1.1 Certification Status Check
```typescript
interface Assessor {
  id: string;
  name: string;
  certificationNumber: string;
  certificationExpiry: Date;
  isActive: boolean;
  specializations: string[];
}

function validateAssessorQualification(assessor: Assessor): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Check certification expiry
  if (assessor.certificationExpiry < new Date()) {
    result.isValid = false;
    result.errors.push({
      code: 'ASSESSOR_CERTIFICATION_EXPIRED',
      message: `Sertifikasi Pejabat Penilai kadaluwarsa pada ${assessor.certificationExpiry.toLocaleDateString('id-ID')}`,
      regulation: 'PMK_85_2024',
      requiresRecertification: true
    });
  }

  // Check upcoming expiry (within 30 days)
  const thirtyDaysFromNow = new Date();
  thirtyDaysFromNow.setDate(thirtyDaysFromNow.getDate() + 30);

  if (assessor.certificationExpiry <= thirtyDaysFromNow) {
    result.warnings.push({
      code: 'ASSESSOR_CERTIFICATION_EXPIRING_SOON',
      message: `Sertifikasi Pejabat Penilai akan kadaluwarsa pada ${assessor.certificationExpiry.toLocaleDateString('id-ID')}`,
      regulation: 'PMK_85_2024',
      daysToExpiry: Math.ceil((assessor.certificationExpiry.getTime() - new Date().getTime()) / (1000 * 60 * 60 * 24))
    });
  }

  // Check active status
  if (!assessor.isActive) {
    result.isValid = false;
    result.errors.push({
      code: 'INACTIVE_ASSESSOR',
      message: 'Pejabat Penilai tidak aktif dan tidak dapat melakukan penilaian',
      regulation: 'PMK_85_2024'
    });
  }

  return result;
}
```

#### 5.1.2 Assessment Authorization
```typescript
interface AssessmentRequest {
  propertyId: string;
  assessorId: string;
  requestedDate: Date;
  assessmentType: 'INITIAL' | 'UPDATE' | 'APPEAL' | 'REVIEW';
}

function validateAssessmentAuthorization(request: AssessmentRequest): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Get assessor details
  const assessor = await getAssessorById(request.assessorId);
  const validationResult = validateAssessorQualification(assessor);

  if (!validationResult.isValid) {
    result.isValid = false;
    result.errors.push(...validationResult.errors);
  }

  // Check if assessor is authorized for assessment type
  if (request.assessmentType === 'APPEAL' && !assessor.specializations.includes('APPEAL_REVIEW')) {
    result.isValid = false;
    result.errors.push({
      code: 'UNAUTHORIZED_ASSESSMENT_TYPE',
      message: 'Pejabat Penilai tidak memiliki spesialisasi untuk penilaian keberatan',
      regulation: 'PMK_85_2024',
      requiredSpecialization: 'APPEAL_REVIEW'
    });
  }

  // Check workload limits
  const currentWorkload = await getAssessorWorkload(request.assessorId, request.requestedDate);
  const maxDailyAssessments = 10; // Configurable limit

  if (currentWorkload >= maxDailyAssessments) {
    result.warnings.push({
      code: 'ASSESSOR_WORKLOAD_LIMIT',
      message: `Pejabat Penilai telah mencapai batas maksimum ${maxDailyAssessments} penilaian hari ini`,
      regulation: 'SYSTEM_LIMIT',
      suggestedReschedule: 'Jadwalkan untuk hari kerja berikutnya'
    });
  }

  return result;
}
```

### 5.2 Assessment Methodology Validation

#### 5.2.1 Market Data Requirements
```typescript
interface AssessmentData {
  propertyId: string;
  comparableTransactions: ComparableTransaction[];
  landValuePerM2: number;
  buildingValuePerM2?: number;
  methodology: 'MARKET_COMPARISON' | 'COST_APPROACH' | 'INCOME_APPROACH';
}

interface ComparableTransaction {
  id: string;
  propertyType: string;
  transactionDate: Date;
  transactionPrice: number;
  location: string;
  distanceToSubject: number; // meters
}

function validateAssessmentMethodology(data: AssessmentData): ValidationResult {
  const result: ValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };

  // Validate comparable transactions
  if (data.methodology === 'MARKET_COMPARISON') {
    if (data.comparableTransactions.length < 3) {
      result.errors.push({
        code: 'INSUFFICIENT_COMPARABLES',
        message: 'Penilaian dengan metode perbandingan pasar membutuhkan minimal 3 transaksi pembanding',
        regulation: 'PMK_85_2024',
        requiredMinimum: 3,
        currentCount: data.comparableTransactions.length
      });
    }

    // Check comparable transaction recency
    const twoYearsAgo = new Date();
    twoYearsAgo.setFullYear(twoYearsAgo.getFullYear() - 2);

    const recentComparables = data.comparableTransactions.filter(c =>
      c.transactionDate >= twoYearsAgo
    );

    if (recentComparables.length < 3) {
      result.warnings.push({
        code: 'OUTDATED_COMPARABLES',
        message: 'Sebaiknya gunakan transaksi pembanding dari 2 tahun terakhir',
        regulation: 'PMK_85_2024',
        recentComparablesCount: recentComparables.length,
        totalComparablesCount: data.comparableTransactions.length
      });
    }

    // Check geographic proximity
    const nearbyComparables = data.comparableTransactions.filter(c =>
      c.distanceToSubject <= 1000 // Within 1km
    );

    if (nearbyComparables.length < 1) {
      result.warnings.push({
        code: 'DISTANT_COMPARABLES',
        message: 'Tidak ada transaksi pembanding dalam radius 1km',
        regulation: 'PMK_85_2024',
        nearestDistance: Math.min(...data.comparableTransactions.map(c => c.distanceToSubject))
      });
    }
  }

  // Validate value reasonableness
  if (data.landValuePerM2 < 1000 || data.landValuePerM2 > 10000000) {
    result.warnings.push({
      code: 'LAND_VALUE_OUT_OF_RANGE',
      message: `Nilai tanah per m² Rp ${data.landValuePerM2.toLocaleString('id-ID')} di luar kisaran normal`,
      regulation: 'VALUATION_GUIDELINES',
      reasonableRange: 'Rp 1,000 - Rp 10,000,000'
    });
  }

  return result;
}
```

---

## 6. Implementation Architecture

### 6.1 Validation Framework Structure

#### 6.1.1 Core Validation Engine
```typescript
class ComplianceValidationEngine {
  private validators: Map<string, ValidationRule> = new Map();

  constructor() {
    this.initializeValidators();
  }

  private initializeValidators() {
    // Register all validation rules
    this.validators.set('TAX_RATE', new TaxRateValidator());
    this.validators.set('NJOPTKP', new NJOPTKPValidator());
    this.validators.set('TAX_CALCULATION', new TaxCalculationValidator());
    this.validators.set('ASSESSOR_QUALIFICATION', new AssessorQualificationValidator());
    this.validators.set('PROPERTY_OBJECT', new PropertyObjectValidator());
  }

  async validate(
    ruleType: string,
    data: any,
    context?: ValidationContext
  ): Promise<ValidationResult> {
    const validator = this.validators.get(ruleType);

    if (!validator) {
      throw new Error(`Unknown validation rule: ${ruleType}`);
    }

    const result = await validator.validate(data, context);

    // Log validation result
    await this.logValidation(ruleType, data, result, context);

    return result;
  }

  async validateCompliance(request: ComplianceValidationRequest): Promise<ComplianceResult> {
    const result: ComplianceResult = {
      isCompliant: true,
      validations: [],
      violations: [],
      warnings: []
    };

    // Execute all relevant validations
    for (const rule of request.rules) {
      const validationResult = await this.validate(rule.ruleType, rule.data, request.context);
      result.validations.push(validationResult);

      if (!validationResult.isValid) {
        result.isCompliant = false;
        result.violations.push(...validationResult.errors);
      }

      if (validationResult.warnings.length > 0) {
        result.warnings.push(...validationResult.warnings);
      }
    }

    return result;
  }

  private async logValidation(
    ruleType: string,
    data: any,
    result: ValidationResult,
    context?: ValidationContext
  ) {
    await db.compliance_logs.create({
      ruleType,
      inputData: JSON.stringify(data),
      validationResults: JSON.stringify(result),
      timestamp: new Date(),
      userId: context?.userId,
      sessionId: context?.sessionId,
      ipAddress: context?.ipAddress
    });
  }
}
```

#### 6.1.2 Validation Middleware
```typescript
// Express/Next.js middleware example
export function complianceValidationMiddleware(ruleTypes: string[]) {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      const validationEngine = new ComplianceValidationEngine();
      const validationRequests: ComplianceValidationRequest[] = [];

      // Build validation requests from request data
      for (const ruleType of ruleTypes) {
        const data = extractDataForRule(req, ruleType);
        if (data) {
          validationRequests.push({
            ruleType,
            data,
            context: {
              userId: req.user?.id,
              sessionId: req.sessionId,
              ipAddress: req.ip,
              timestamp: new Date()
            }
          });
        }
      }

      // Execute validations
      const complianceResult = await validationEngine.validateCompliance({
        rules: validationRequests,
        context: {
          userId: req.user?.id,
          sessionId: req.sessionId,
          ipAddress: req.ip
        }
      });

      // Handle non-compliance
      if (!complianceResult.isCompliant) {
        // Format user-friendly error message
        const errorMessage = complianceResult.violations
          .map(v => v.message)
          .join('; ');

        return res.status(400).json({
          success: false,
          message: 'Validasi kepatuhan gagal',
          violations: complianceResult.violations,
          warnings: complianceResult.warnings
        });
      }

      // Attach warnings to request if present
      if (complianceResult.warnings.length > 0) {
        req.complianceWarnings = complianceResult.warnings;
      }

      next();
    } catch (error) {
      console.error('Compliance validation error:', error);
      res.status(500).json({
        success: false,
        message: 'Internal compliance validation error'
      });
    }
  };
}
```

### 6.2 Database Schema for Compliance

#### 6.2.1 Compliance Rules Table
```sql
CREATE TABLE compliance_rules (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  rule_code VARCHAR(100) UNIQUE NOT NULL,
  rule_name VARCHAR(200) NOT NULL,
  regulation_code VARCHAR(100),
  description TEXT,
  validation_type VARCHAR(50) NOT NULL, -- 'CONFIGURATION', 'DATA', 'CALCULATION'
  severity VARCHAR(20) NOT NULL, -- 'ERROR', 'WARNING'
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_compliance_rules_code ON compliance_rules(rule_code);
CREATE INDEX idx_compliance_rules_regulation ON compliance_rules(regulation_code);
CREATE INDEX idx_compliance_rules_active ON compliance_rules(is_active);
```

#### 6.2.2 Compliance Logs Table
```sql
CREATE TABLE compliance_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  rule_code VARCHAR(100) NOT NULL REFERENCES compliance_rules(rule_code),
  input_data JSONB NOT NULL,
  validation_results JSONB NOT NULL,
  user_id UUID REFERENCES users(id),
  session_id VARCHAR(255),
  ip_address INET,
  timestamp TIMESTAMP DEFAULT NOW(),
  execution_time_ms INTEGER
);

CREATE INDEX idx_compliance_logs_rule_timestamp ON compliance_logs(rule_code, timestamp);
CREATE INDEX idx_compliance_logs_user_timestamp ON compliance_logs(user_id, timestamp);
CREATE INDEX idx_compliance_logs_ip_timestamp ON compliance_logs(ip_address, timestamp);
```

#### 6.2.3 Regulatory Configuration Table
```sql
CREATE TABLE regulatory_configuration (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  parameter_name VARCHAR(100) UNIQUE NOT NULL,
  parameter_value JSONB NOT NULL,
  data_source VARCHAR(100), -- 'PERDA', 'SYSTEM_DEFAULT', 'USER_OVERRIDE'
  effective_date DATE NOT NULL,
  expiry_date DATE,
  perda_reference VARCHAR(100),
  description TEXT,
  created_by UUID REFERENCES users(id),
  approved_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  CONSTRAINT valid_parameter_range CHECK (
    (expiry_date IS NULL OR expiry_date > effective_date)
  )
);

CREATE INDEX idx_regulatory_config_effective ON regulatory_configuration(effective_date, expiry_date);
CREATE INDEX idx_regulatory_config_parameter ON regulatory_configuration(parameter_name);
```

---

## 7. Configuration Management

### 7.1 Regulatory Parameter Management

#### 7.1.1 Configuration Interface
```typescript
interface RegulatoryParameter {
  id: string;
  name: string;
  value: any;
  type: 'NUMBER' | 'STRING' | 'JSON' | 'BOOLEAN';
  minimum?: number;
  maximum?: number;
  description: string;
  regulation: string;
  isEditable: boolean;
  requiresApproval: boolean;
}

class RegulatoryConfigurationService {
  async updateParameter(
    parameterId: string,
    newValue: any,
    requestedBy: string
  ): Promise<ConfigurationUpdateResult> {
    // Get current parameter
    const currentParam = await this.getRegulatoryParameter(parameterId);

    // Validate new value
    const validationResult = this.validateParameterValue(currentParam, newValue);

    if (!validationResult.isValid) {
      throw new ValidationError('Invalid parameter value', validationResult.errors);
    }

    // Check if approval is required
    if (currentParam.requiresApproval) {
      return await this.createApprovalRequest(currentParam, newValue, requestedBy);
    } else {
      return await this.updateParameterDirectly(currentParam, newValue, requestedBy);
    }
  }

  private validateParameterValue(param: RegulatoryParameter, value: any): ValidationResult {
    const result: ValidationResult = {
      isValid: true,
      errors: []
    };

    // Type validation
    if (param.type === 'NUMBER' && typeof value !== 'number') {
      result.isValid = false;
      result.errors.push({
        code: 'INVALID_TYPE',
        message: `Parameter ${param.name} harus berupa angka`
      });
    }

    // Range validation
    if (param.type === 'NUMBER' && typeof value === 'number') {
      if (param.minimum !== undefined && value < param.minimum) {
        result.isValid = false;
        result.errors.push({
          code: 'BELOW_MINIMUM',
          message: `Nilai ${value} di bawah minimum ${param.minimum} untuk parameter ${param.name}`,
          regulation: param.regulation
        });
      }

      if (param.maximum !== undefined && value > param.maximum) {
        result.isValid = false;
        result.errors.push({
          code: 'ABOVE_MAXIMUM',
          message: `Nilai ${value} di atas maksimum ${param.maximum} untuk parameter ${param.name}`,
          regulation: param.regulation
        });
      }
    }

    return result;
  }

  private async createApprovalRequest(
    param: RegulatoryParameter,
    newValue: any,
    requestedBy: string
  ): Promise<ConfigurationUpdateResult> {
    const approvalRequest = await db.approval_requests.create({
      entityType: 'REGULATORY_PARAMETER',
      entityId: param.id,
      entityTypeLabel: param.name,
      oldValue: param.value,
      newValue: newValue,
      requestedBy,
      status: 'PENDING',
      approverRoles: ['SYSTEM_ADMIN', 'PIMPINAN_DAERAH'],
      description: `Update parameter regulasi: ${param.name} dari ${param.value} menjadi ${newValue}`
    });

    return {
      success: false,
      requiresApproval: true,
      approvalRequestId: approvalRequest.id,
      message: `Perubahan parameter ${param.name} membutuhkan persetujuan`
    };
  }
}
```

#### 7.1.2 Tax Rate Configuration UI Component
```typescript
export function TaxRateConfiguration() {
  const [taxRate, setTaxRate] = useState(0.005);
  const [validationResult, setValidationResult] = useState<ValidationResult | null>(null);

  const handleRateChange = async (newRate: number) => {
    setTaxRate(newRate);

    // Validate in real-time
    const validation = await validateTaxRateConfiguration(newRate);
    setValidationResult(validation);
  };

  return (
    <div className="space-y-4">
      <div>
        <label className="block text-sm font-medium mb-2">
          Tarif PBB-P2 (%)
        </label>
        <div className="relative">
          <input
            type="number"
            value={taxRate * 100}
            onChange={(e) => handleRateChange(Number(e.target.value) / 100)}
            step="0.01"
            min="0"
            max="0.5"
            className="w-full px-3 py-2 border rounded-lg"
          />
          <span className="absolute right-3 top-2.5 text-gray-500">%</span>
        </div>
      </div>

      {validationResult && (
        <div className={`p-4 rounded-lg ${
          validationResult.isValid
            ? 'bg-green-50 border border-green-200'
            : 'bg-red-50 border border-red-200'
        }`}>
          <h3 className="font-semibold mb-2">
            Validasi Kepatuhan
          </h3>
          {validationResult.errors.length > 0 && (
            <ul className="list-disc list-inside text-red-700 space-y-1">
              {validationResult.errors.map((error, index) => (
                <li key={index} className="text-sm">
                  {error.message}
                </li>
              ))}
            </ul>
          )}
          {validationResult.warnings.length > 0 && (
            <ul className="list-disc list-inside text-yellow-700 space-y-1">
              {validationResult.warnings.map((warning, index) => (
                <li key={index} className="text-sm">
                  {warning.message}
                </li>
              ))}
            </ul>
          )}
          {validationResult.isValid && validationResult.errors.length === 0 && (
            <p className="text-green-700 text-sm">
              ✓ Konfigurasi tarif pajak valid dan patuh terhadap regulasi
            </p>
          )}
        </div>
      )}

      <div className="text-xs text-gray-600">
        <p>Batas maksimal tarif PBB-P2 adalah 0.5% (UU HKPD Pasal 41(1))</p>
        <p>Nilai saat ini: {(taxRate * 100).toFixed(2)}%</p>
      </div>
    </div>
  );
}
```

### 7.2 Parameter Versioning and History

#### 7.2.1 Change Tracking System
```typescript
interface RegulatoryParameterChange {
  id: string;
  parameterId: string;
  parameterName: string;
  oldValue: any;
  newValue: any;
  changedBy: string;
  changedAt: Date;
  approvedBy?: string;
  approvedAt?: Date;
  reason: string;
  effectiveDate: Date;
}

class RegulatoryParameterHistoryService {
  async logParameterChange(
    change: Omit<RegulatoryParameterChange, 'id' | 'changedAt'>
  ): Promise<void> {
    await db.regulatory_parameter_history.create({
      ...change,
      changedAt: new Date(),
      changeHash: this.generateChangeHash(change)
    });
  }

  async getParameterHistory(parameterId: string): Promise<RegulatoryParameterChange[]> {
    return await db.regulatory_parameter_history
      .where({ parameterId })
      .orderBy('effectiveDate', 'desc')
      .limit(50);
  }

  async rollbackParameter(
    historyId: string,
    requestedBy: string,
    reason: string
  ): Promise<void> {
    const history = await db.regulatory_parameter_history.findUnique({
      where: { id: historyId }
    });

    if (!history) {
      throw new Error('History record not found');
    }

    // Create new record with rolled back value
    await this.logParameterChange({
      parameterId: history.parameterId,
      parameterName: history.parameterName,
      oldValue: history.newValue,
      newValue: history.oldValue,
      changedBy: requestedBy,
      reason: `Rollback dari ${historyId}: ${reason}`,
      effectiveDate: new Date()
    });

    // Update current parameter value
    await db.regulatory_configuration.update({
      where: { parameter_name: history.parameterName },
      data: {
        parameter_value: history.oldValue,
        updated_at: new Date()
      }
    });
  }

  private generateChangeHash(change: Omit<RegulatoryParameterChange, 'id' | 'changedAt'>): string {
    const changeString = JSON.stringify({
      parameterId: change.parameterId,
      oldValue: change.oldValue,
      newValue: change.newValue,
      effectiveDate: change.effectiveDate
    });

    return crypto.createHash('sha256').update(changeString).digest('hex');
  }
}
```

---

## 8. Audit and Reporting

### 8.1 Compliance Audit System

#### 8.1.1 Real-time Monitoring Dashboard
```typescript
interface ComplianceMetrics {
  totalValidations: number;
  successRate: number;
  violationsByRule: Record<string, number>;
  violationsByUser: Record<string, number>;
  topViolations: Array<{
    ruleCode: string;
    count: number;
    lastOccurrence: Date;
  }>;
  complianceTrend: Array<{
    date: Date;
    successRate: number;
  }>;
}

class ComplianceAuditService {
  async generateComplianceReport(
    startDate: Date,
    endDate: Date
  ): Promise<ComplianceMetrics> {
    const [
      totalValidations,
      violations,
      users,
      trendData
    ] = await Promise.all([
        this.getTotalValidations(startDate, endDate),
        this.getViolations(startDate, endDate),
        this.getUserViolationCounts(startDate, endDate),
        this.getTrendData(startDate, endDate)
      ]);

    return {
      totalValidations,
      successRate: ((totalValidations - violations.length) / totalValidations) * 100,
      violationsByRule: this.groupViolationsByRule(violations),
      violationsByUser: this.groupViolationsByUser(violations),
      topViolations: this.getTopViolations(violations),
      complianceTrend: trendData
    };
  }

  private async getTotalValidations(startDate: Date, endDate: Date): Promise<number> {
    const result = await db.compliance_logs.count({
      where: {
        timestamp: {
          gte: startDate,
          lte: endDate
        }
      }
    });
    return result;
  }

  private async getViolations(startDate: Date, endDate: Date): Promise<any[]> {
    return await db.compliance_logs.findMany({
      where: {
        timestamp: {
          gte: startDate,
          lte: endDate
        },
        validation_results: {
          path: '$.isValid',
          equals: false
        }
      },
      include: {
        users: {
          select: {
            id: true,
            full_name: true,
            email: true
          }
        }
      }
    });
  }

  // Additional helper methods for data aggregation...
}
```

#### 8.1.2 Compliance Report Generation
```typescript
export function ComplianceReport({ metrics, period }: { metrics: ComplianceMetrics, period: string }) {
  return (
    <div className="space-y-6">
      {/* Executive Summary */}
      <div className="bg-white p-6 rounded-lg shadow">
        <h2 className="text-xl font-bold mb-4">Ringkasan Kepatuhan {period}</h2>
        <div className="grid grid-cols-3 gap-4">
          <div className="text-center p-4 bg-blue-50 rounded">
            <div className="text-2xl font-bold text-blue-600">
              {metrics.totalValidations.toLocaleString('id-ID')}
            </div>
            <div className="text-sm text-gray-600">Total Validasi</div>
          </div>
          <div className="text-center p-4 bg-green-50 rounded">
            <div className="text-2xl font-bold text-green-600">
              {metrics.successRate.toFixed(1)}%
            </div>
            <div className="text-sm text-gray-600">Tingkat Kepatuhan</div>
          </div>
          <div className="text-center p-4 bg-red-50 rounded">
            <div className="text-2xl font-bold text-red-600">
              {metrics.totalValidations - Math.floor(metrics.totalValidations * metrics.successRate / 100)}
            </div>
            <div className="text-sm text-gray-600">Pelanggaran</div>
          </div>
        </div>
      </div>

      {/* Top Violations */}
      <div className="bg-white p-6 rounded-lg shadow">
        <h3 className="text-lg font-semibold mb-4">Pelanggaran Teratas</h3>
        <div className="overflow-x-auto">
          <table className="min-w-full">
            <thead>
              <tr className="border-b">
                <th className="text-left py-2">Aturan</th>
                <th className="text-left py-2">Jumlah</th>
                <th className="text-left py-2">Terakhir Terjadi</th>
              </tr>
            </thead>
            <tbody>
              {metrics.topViolations.map((violation, index) => (
                <tr key={index} className="border-b">
                  <td className="py-2">{violation.ruleCode}</td>
                  <td className="py-2">{violation.count}</td>
                  <td className="py-2">
                    {new Date(violation.lastOccurrence).toLocaleDateString('id-ID')}
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </div>

      {/* Compliance Trend */}
      <div className="bg-white p-6 rounded-lg shadow">
        <h3 className="text-lg font-semibold mb-4">Tren Kepatuhan</h3>
        <ComplianceTrendChart data={metrics.complianceTrend} />
      </div>
    </div>
  );
}
```

### 8.2 Regulatory Compliance Certificate

#### 8.2.1 Compliance Certificate Generation
```typescript
interface ComplianceCertificate {
  generatedAt: Date;
  period: {
    startDate: Date;
    endDate: Date;
  };
  systemVersion: string;
  complianceRate: number;
  totalValidations: number;
  violations: number;
  criticalViolations: number;
  certifications: Array<{
    regulation: string;
    status: 'COMPLIANT' | 'NON_COMPLIANT' | 'PARTIALLY_COMPLIANT';
    details: string;
  }>;
  generatedBy: string;
  approvedBy?: string;
}

class ComplianceCertificateService {
  async generateCertificate(
    period: { startDate: Date; endDate: Date },
    generatedBy: string
  ): Promise<ComplianceCertificate> {
    // Calculate compliance metrics
    const metrics = await this.complianceAuditService.generateComplianceReport(
      period.startDate,
      period.endDate
    );

    // Check compliance with each regulation
    const certifications = await this.checkRegulatoryCompliance(period);

    // Generate certificate
    const certificate: ComplianceCertificate = {
      generatedAt: new Date(),
      period,
      systemVersion: process.env.APP_VERSION || '1.0.0',
      complianceRate: metrics.successRate,
      totalValidations: metrics.totalValidations,
      violations: metrics.totalValidations - Math.floor(metrics.totalValidations * metrics.successRate / 100),
      criticalViolations: this.countCriticalViolations(metrics.violationsByRule),
      certifications,
      generatedBy
    };

    // Save certificate to database
    await this.saveCertificate(certificate);

    return certificate;
  }

  private async checkRegulatoryCompliance(
    period: { startDate: Date; endDate: Date }
  ): Promise<Array<{
    regulation: string;
    status: 'COMPLIANT' | 'NON_COMPLIANT' | 'PARTIALLY_COMPLIANT';
    details: string;
  }>> {
    const regulations = [
      { code: 'UU_HKPD_41_1', name: 'Batas Maksimal Tarif 0.5%' },
      { code: 'UU_HKPD_40_3', name: 'NJOPTKP Minimum Rp 10,000,000' },
      { code: 'UU_HKPD_40_4', name: 'Aplikasi NJOPTKP per WP' },
      { code: 'PP_35_2023', name: 'Tanggal Acuan 1 Januari' },
      { code: 'PMK_85_2024', name: 'Kualifikasi Pejabat Penilai' }
    ];

    const certifications = [];

    for (const regulation of regulations) {
      const compliance = await this.checkSingleRegulationCompliance(regulation.code, period);
      certifications.push({
        regulation: regulation.name,
        status: compliance.status,
        details: compliance.details
      });
    }

    return certifications;
  }
}
```

---

## 9. Testing and Validation

### 9.1 Unit Testing Strategy

#### 9.1.1 Validation Test Cases
```typescript
// Test cases for tax calculation validation
describe('Tax Calculation Validation', () => {
  let validationEngine: ComplianceValidationEngine;

  beforeEach(() => {
    validationEngine = new ComplianceValidationEngine();
  });

  describe('Basic Tax Formula Validation', () => {
    it('should validate correct tax calculation', async () => {
      const calculation: TaxCalculation = {
        njop: 50000000,
        njoptkp: 10000000,
        tarif: 0.005,
        pbbTerutang: 200000 // Expected: 0.005 * (50000000 - 10000000) = 200000
      };

      const result = await validationEngine.validate('TAX_CALCULATION', calculation);

      expect(result.isValid).toBe(true);
      expect(result.errors).toHaveLength(0);
    });

    it('should reject incorrect tax calculation', async () => {
      const calculation: TaxCalculation = {
        njop: 50000000,
        njoptkp: 10000000,
        tarif: 0.005,
        pbbTerutang: 250000 // Wrong calculation
      };

      const result = await validationEngine.validate('TAX_CALCULATION', calculation);

      expect(result.isValid).toBe(false);
      expect(result.errors).toHaveLength(1);
      expect(result.errors[0].code).toBe('CALCULATION_FORMULA_ERROR');
    });

    it('should reject tax rate above 0.5%', async () => {
      const calculation: TaxCalculation = {
        njop: 50000000,
        njoptkp: 10000000,
        tarif: 0.006, // 0.6% - above limit
        pbbTerutang: 240000
      };

      const result = await validationEngine.validate('TAX_CALCULATION', calculation);

      expect(result.isValid).toBe(false);
      expect(result.errors.some(e => e.code === 'TAX_RATE_EXCEEDED')).toBe(true);
    });

    it('should reject NJOPTKP below minimum', async () => {
      const calculation: TaxCalculation = {
        njop: 50000000,
        njoptkp: 8000000, // Below Rp 10,000,000
        tarif: 0.005,
        pbbTerutang: 210000
      };

      const result = await validationEngine.validate('TAX_CALCULATION', calculation);

      expect(result.isValid).toBe(false);
      expect(result.errors.some(e => e.code === 'NJOPTKP_TOO_LOW')).toBe(true);
    });
  });

  describe('NJOPTKP Application Logic', () => {
    it('should apply NJOPTKP only to highest value property', async () => {
      const taxpayerData: TaxpayerProperties = {
        taxpayerId: 'taxpayer-1',
        year: 2024,
        properties: [
          {
            id: 'prop-1',
            nop: '12.34.56.7890-1234.5',
            njopBumi: 100000000, // Highest value
            njopBangunan: 20000000,
            njoptkpApplied: 10000000
          },
          {
            id: 'prop-2',
            nop: '12.34.56.7890-1234.6',
            njopBumi: 50000000,
            njopBangunan: 10000000,
            njoptkpApplied: 0
          }
        ]
      };

      const result = await validationEngine.validate('NJOPTKP_APPLICATION', taxpayerData);

      expect(result.isValid).toBe(true);
    });

    it('should reject NJOPTKP applied to multiple properties', async () => {
      const taxpayerData: TaxpayerProperties = {
        taxpayerId: 'taxpayer-1',
        year: 2024,
        properties: [
          {
            id: 'prop-1',
            nop: '12.34.56.7890-1234.5',
            njopBumi: 100000000,
            njopBangunan: 20000000,
            njoptkpApplied: 10000000
          },
          {
            id: 'prop-2',
            nop: '12.34.56.7890-1234.6',
            njopBumi: 50000000,
            njopBangunan: 10000000,
            njoptkpApplied: 5000000 // Error: NJOPTKP applied to second property
          }
        ]
      };

      const result = await validationEngine.validate('NJOPTKP_APPLICATION', taxpayerData);

      expect(result.isValid).toBe(false);
      expect(result.errors.some(e => e.code === 'MULTIPLE_NJOPTKP_APPLICATION')).toBe(true);
    });
  });
});
```

#### 9.1.2 Integration Testing Strategy
```typescript
// Integration test for compliance middleware
describe('Compliance Middleware Integration', () => {
  let app: Express;
  let mockAuth: MockAuth;

  beforeEach(() => {
    mockAuth = new MockAuth();
    app = createTestApp({
      auth: mockAuth,
      compliance: new ComplianceValidationEngine()
    });
  });

  describe('API Endpoints with Compliance Validation', () => {
    it('should block non-compliant tax rate updates', async () => {
      const adminUser = await mockAuth.createUser({ role: 'SYSTEM_ADMIN' });
      const token = await mockAuth.login(adminUser);

      const response = await request(app)
        .post('/api/config/tax-rate')
        .set('Authorization', `Bearer ${token}`)
        .send({ rate: 0.006 }) // 0.6% - above limit
        .expect(400);

      expect(response.body.success).toBe(false);
      expect(response.body.violations).toHaveLength(1);
      expect(response.body.violations[0].code).toBe('RATE_EXCEEDS_MAXIMUM');
    });

    it('should allow compliant tax rate updates', async () => {
      const adminUser = await mockAuth.createUser({ role: 'SYSTEM_ADMIN' });
      const token = await mockAuth.login(adminUser);

      const response = await request(app)
        .post('/api/config/tax-rate')
        .set('Authorization', `Bearer ${token}`)
        .send({ rate: 0.004 }) // 0.4% - within limit
        .expect(200);

      expect(response.body.success).toBe(true);
    });

    it('should log all validation attempts', async () => {
      const adminUser = await mockAuth.createUser({ role: 'SYSTEM_ADMIN' });
      const token = await mockAuth.login(adminUser);

      await request(app)
        .post('/api/config/tax-rate')
        .set('Authorization', `Bearer ${token}`)
        .send({ rate: 0.007 })
        .expect(400);

      // Check compliance log was created
      const complianceLogs = await db.compliance_logs.findMany({
        where: {
          user_id: adminUser.id,
          rule_code: 'TAX_RATE'
        }
      });

      expect(complianceLogs).toHaveLength(1);
      expect(JSON.parse(complianceLogs[0].validation_results).isValid).toBe(false);
    });
  });
});
```

### 9.2 Performance Testing

#### 9.2.1 Validation Performance Benchmarks
```typescript
describe('Compliance Validation Performance', () => {
  let validationEngine: ComplianceValidationEngine;

  beforeAll(() => {
    validationEngine = new ComplianceValidationEngine();
  });

  describe('Single Validation Performance', () => {
    it('should validate tax calculation under 50ms', async () => {
      const calculation: TaxCalculation = {
        njop: 50000000,
        njoptkp: 10000000,
        tarif: 0.005,
        pbbTerutang: 200000
      };

      const startTime = performance.now();
      const result = await validationEngine.validate('TAX_CALCULATION', calculation);
      const endTime = performance.now();

      expect(endTime - startTime).toBeLessThan(50);
      expect(result.isValid).toBe(true);
    });

    it('should validate property object under 30ms', async () => {
      const property: PropertyObject = {
        id: 'prop-1',
        nop: '12.34.56.7890-1234.5',
        luasTanah: 100,
        luasBangunan: 80,
        njopBumi: 1000000,
        njopBangunan: 800000,
        tahunPajak: 2024
      };

      const startTime = performance.now();
      const result = await validationEngine.validate('PROPERTY_OBJECT', property);
      const endTime = performance.now();

      expect(endTime - startTime).toBeLessThan(30);
      expect(result.isValid).toBe(true);
    });
  });

  describe('Batch Validation Performance', () => {
    it('should validate 1000 tax calculations under 1 second', async () => {
      const calculations: TaxCalculation[] = Array.from({ length: 1000 }, (_, i) => ({
        njop: 50000000 + (i * 10000),
        njoptkp: 10000000,
        tarif: 0.005,
        pbbTerutang: 0.005 * (50000000 + (i * 10000) - 10000000)
      }));

      const startTime = performance.now();

      for (const calculation of calculations) {
        await validationEngine.validate('TAX_CALCULATION', calculation);
      }

      const endTime = performance.now();

      expect(endTime - startTime).toBeLessThan(1000);
    });

    it('should handle concurrent validations efficiently', async () => {
      const concurrentCalculations: TaxCalculation[] = Array.from({ length: 100 }, (_, i) => ({
        njop: 50000000 + (i * 50000),
        njoptkp: 10000000,
        tarif: 0.005,
        pbbTerutang: 0.005 * (50000000 + (i * 50000) - 10000000)
      }));

      const startTime = performance.now();

      const promises = concurrentCalculations.map(calculation =>
        validationEngine.validate('TAX_CALCULATION', calculation)
      );

      const results = await Promise.all(promises);
      const endTime = performance.now();

      expect(endTime - startTime).toBeLessThan(500); // Concurrent should be faster
      expect(results.every(result => result.isValid)).toBe(true);
    });
  });
});
```

---

## 10. Compliance Monitoring

### 10.1 Real-time Monitoring System

#### 10.1.1 Compliance Monitoring Dashboard
```typescript
interface ComplianceMetrics {
  currentRate: number;
  trend: 'improving' | 'stable' | 'declining';
  criticalViolations: number;
  warnings: number;
  byRegulation: Record<string, {
    total: number;
    violations: number;
    complianceRate: number;
  }>;
  topIssues: Array<{
    ruleCode: string;
    message: string;
    count: number;
    trend: 'increasing' | 'stable' | 'decreasing';
  }>;
}

class ComplianceMonitoringService {
  private metricsCache: Map<string, ComplianceMetrics> = new Map();
  private alertThresholds = {
    minimumComplianceRate: 95, // 95%
    maximumCriticalViolations: 5, // per day
    maximumWarningRate: 10 // 10% of validations
  };

  async getRealtimeMetrics(): Promise<ComplianceMetrics> {
    const cacheKey = `metrics_${new Date().toDateString()}`;

    if (this.metricsCache.has(cacheKey)) {
      return this.metricsCache.get(cacheKey)!;
    }

    const metrics = await this.calculateMetrics();
    this.metricsCache.set(cacheKey, metrics);

    // Check for alerts
    await this.checkForAlerts(metrics);

    return metrics;
  }

  private async calculateMetrics(): Promise<ComplianceMetrics> {
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const tomorrow = new Date(today);
    tomorrow.setDate(tomorrow.getDate() + 1);

    const [logs, yesterdayMetrics] = await Promise.all([
      this.getTodayLogs(today, tomorrow),
      this.getYesterdayMetrics(today)
    ]);

    const metrics: ComplianceMetrics = {
      currentRate: this.calculateComplianceRate(logs),
      trend: this.calculateTrend(logs, yesterdayMetrics),
      criticalViolations: this.countCriticalViolations(logs),
      warnings: this.countWarnings(logs),
      byRegulation: this.groupByRegulation(logs),
      topIssues: this.identifyTopIssues(logs)
    };

    return metrics;
  }

  private async checkForAlerts(metrics: ComplianceMetrics): Promise<void> {
    const alerts = [];

    // Check compliance rate threshold
    if (metrics.currentRate < this.alertThresholds.minimumComplianceRate) {
      alerts.push({
        type: 'LOW_COMPLIANCE_RATE',
        severity: 'HIGH',
        message: `Tingkat kepatuhan ${metrics.currentRate.toFixed(1)}% di bawah threshold ${this.alertThresholds.minimumComplianceRate}%`,
        timestamp: new Date()
      });
    }

    // Check critical violations threshold
    if (metrics.criticalViolations > this.alertThresholds.maximumCriticalViolations) {
      alerts.push({
        type: 'HIGH_CRITICAL_VIOLATIONS',
        severity: 'CRITICAL',
        message: `${metrics.criticalViolations} pelanggaran kritis melebihi threshold ${this.alertThresholds.maximumCriticalViolations}`,
        timestamp: new Date()
      });
    }

    // Send alerts if any
    if (alerts.length > 0) {
      await this.sendAlerts(alerts);
    }
  }

  private async sendAlerts(alerts: Alert[]): Promise<void> {
    for (const alert of alerts) {
      // Send email to compliance team
      await this.sendEmailAlert(alert);

      // Log alert for audit purposes
      await db.compliance_alerts.create({
        ...alert,
        sent_at: new Date(),
        status: 'ACTIVE'
      });

      // For critical alerts, also send SMS
      if (alert.severity === 'CRITICAL') {
        await this.sendSMSAlert(alert);
      }
    }
  }
}
```

#### 10.1.2 Alert System Integration
```typescript
// Webhook for real-time compliance alerts
export async function complianceAlertWebhook(req: Request, res: Response) {
  const { alertType, severity, message, metrics } = req.body;

  try {
    // Log the alert
    await db.compliance_alerts.create({
      alert_type: alertType,
      severity,
      message,
      metrics: JSON.stringify(metrics),
      received_at: new Date(),
      processed: false
    });

    // Route alert based on severity
    switch (severity) {
      case 'CRITICAL':
        await sendCriticalAlert(message, metrics);
        break;
      case 'HIGH':
        await sendHighPriorityAlert(message, metrics);
        break;
      case 'MEDIUM':
        await sendMediumPriorityAlert(message, metrics);
        break;
      default:
        await sendStandardAlert(message, metrics);
    }

    res.json({ success: true, alertId: alert.id });
  } catch (error) {
    console.error('Compliance alert webhook error:', error);
    res.status(500).json({ success: false, error: 'Failed to process alert' });
  }
}

async function sendCriticalAlert(message: string, metrics: ComplianceMetrics) {
  // Send email to compliance team
  await emailService.send({
    to: 'compliance-team@mamberamorakab.go.id',
    subject: '🚨 CRITICAL: Compliance Alert - PBB-P2 System',
    html: `
      <h2>Critical Compliance Alert</h2>
      <p>${message}</p>
      <h3>Current Metrics:</h3>
      <ul>
        <li>Compliance Rate: ${metrics.currentRate.toFixed(1)}%</li>
        <li>Critical Violations: ${metrics.criticalViolations}</li>
        <li>Trend: ${metrics.trend}</li>
      </ul>
      <p><strong>Immediate action required!</strong></p>
    `
  });

  // Send SMS to on-call compliance officer
  await smsService.send({
    to: process.env.COMPLIANCE_OFFICER_PHONE,
    message: `CRITICAL: ${message.substring(0, 160)}`
  });

  // Create incident in monitoring system
  await incidentService.create({
    title: 'Critical Compliance Violation',
    description: message,
    severity: 'CRITICAL',
    category: 'COMPLIANCE'
  });
}
```

### 10.2 Periodic Compliance Reviews

#### 10.2.1 Weekly Compliance Review Process
```typescript
interface ComplianceReviewConfig {
  reviewPeriod: {
    startDate: Date;
    endDate: Date;
  };
  reviewers: string[]; // User IDs
  focusAreas: string[]; // Regulation codes to focus on
  threshold: {
    minimumImprovement: number;
    maximumRegression: number;
  };
}

class ComplianceReviewService {
  async generateWeeklyReview(): Promise<ComplianceReviewReport> {
    const endDate = new Date();
    const startDate = new Date(endDate);
    startDate.setDate(startDate.getDate() - 7);

    const config: ComplianceReviewConfig = {
      reviewPeriod: { startDate, endDate },
      reviewers: await this.getReviewTeam(),
      focusAreas: ['UU_HKPD_41_1', 'UU_HKPD_40_3', 'PP_35_2023'],
      threshold: {
        minimumImprovement: 2, // 2% improvement
        maximumRegression: -1 // Maximum 1% regression
      }
    };

    const report = await this.buildReviewReport(config);

    // Schedule review meeting
    await this.scheduleReviewMeeting(report);

    return report;
  }

  private async buildReviewReport(config: ComplianceReviewConfig): Promise<ComplianceReviewReport> {
    const [currentMetrics, previousMetrics, detailedAnalysis] = await Promise.all([
      this.getPeriodMetrics(config.reviewPeriod),
      this.getPreviousPeriodMetrics(config.reviewPeriod.startDate),
      this.analyzeFocusAreas(config.focusAreas, config.reviewPeriod)
    ]);

    const performanceAnalysis = this.analyzePerformance(currentMetrics, previousMetrics, config.threshold);

    const recommendations = this.generateRecommendations(detailedAnalysis, performanceAnalysis);

    return {
      period: config.reviewPeriod,
      generatedAt: new Date(),
      reviewers: config.reviewers,
      currentMetrics,
      previousMetrics,
      performanceAnalysis,
      detailedAnalysis,
      recommendations,
      actionItems: this.createActionItems(recommendations)
    };
  }

  private async scheduleReviewMeeting(report: ComplianceReviewReport): Promise<void> {
    const meetingData = {
      title: `Weekly Compliance Review - ${report.period.startDate.toLocaleDateString('id-ID')} to ${report.period.endDate.toLocaleDateString('id-ID')}`,
      description: `Review of PBB-P2 system compliance with Indonesian tax regulations`,
      attendees: report.reviewers,
      duration: 60, // minutes
      scheduledTime: this.getNextMeetingTime(),
      attachments: [this.generateReportAttachment(report)]
    };

    await calendarService.createMeeting(meetingData);

    // Send notifications
    await notificationService.sendMeetingNotification(meetingData);
  }
}
```

---

## Implementation Checklist

### Development Phase Checklist
- [ ] Implement core validation engine
- [ ] Create database schema for compliance tracking
- [ ] Develop middleware for API validation
- [ ] Build regulatory configuration management
- [ ] Implement real-time monitoring dashboard
- [ ] Create audit and reporting system

### Testing Phase Checklist
- [ ] Unit tests for all validation rules
- [ ] Integration tests for middleware
- [ ] Performance testing for validation engine
- [ ] Security testing for compliance system
- [ ] User acceptance testing for compliance interface
- [ ] Load testing for high-volume scenarios

### Deployment Phase Checklist
- [ ] Configure production compliance monitoring
- [ ] Set up alert notification system
- [ ] Deploy compliance dashboard
- [ ] Initialize compliance baseline metrics
- [ ] Train users on compliance procedures
- [ ] Document compliance processes

### Maintenance Phase Checklist
- [ ] Schedule regular compliance reviews
- [ ] Monitor compliance metrics daily
- [ ] Update validation rules for regulation changes
- [ ] Review and optimize performance
- [ ] Conduct periodic security audits
- [ ] Generate monthly compliance certificates

---

## Conclusion

This Regulatory Compliance Validation Framework provides a comprehensive solution for ensuring PBB-P2 Mamberamo Raya system adherence to Indonesian tax regulations. The framework delivers:

1. **Automated Compliance**: Real-time validation prevents non-compliant operations
2. **Comprehensive Coverage**: Addresses all major regulatory requirements
3. **Audit Ready**: Complete logging and reporting capabilities
4. **Performance Optimized**: Efficient validation processing at scale
5. **Future Ready**: Flexible architecture for regulatory updates

Key benefits include:
- **Risk Mitigation**: Prevents regulatory violations and penalties
- **Operational Efficiency**: Automated compliance reduces manual oversight
- **Transparency**: Clear audit trail for regulatory inspections
- **Confidence**: Assurance of system compliance with Indonesian law
- **Scalability**: Framework grows with system complexity

The framework should be reviewed quarterly and updated whenever new regulations are introduced or existing regulations are modified.

---

**Document Status**: Final - Ready for Implementation
**Implementation Priority**: High - Core system dependency
**Review Frequency**: Quarterly or when regulations change
**Stakeholders**: BP2RD Management, Legal Team, IT Security, System Administrators