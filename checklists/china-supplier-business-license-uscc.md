# China Supplier Business License (`18-Digit USCC`) & Bank Verification Checklist

Pre-deposit due-diligence checklist for verifying whether a prospective Chinese supplier is a legitimate, active manufacturer before wiring a 30% deposit.

> **Interactive Tools & Guides:** [0–100 China Supplier Risk Scorecard](https://sourcingagencyinchina.com/china-supplier-risk-scorecard) · [USCC Verification Guide](https://sourcingagencyinchina.com/verify-china-supplier-business-license) · [Beneficiary Bank Account Verification Guide](https://sourcingagencyinchina.com/china-supplier-bank-account-verification-guide)

---

## 1. Decode the 18-Digit Unified Social Credit Code (USCC / 统一社会信用代码)

Every registered mainland China company has a single **18-character alphanumeric USCC** printed at the top-left of its official Business License (`营业执照`).

```text
Example Structure:  [91] [440300] [MA5XXXXXX] [X]
                     │      │          │        │
                     │      │          │        └─ Digit 18: ISO 7064 Mod-31 check digit
                     │      │          └────────── Digits 9–17: Organization Code (组织机构代码)
                     │      └───────────────────── Digits 3–8: Administrative Region Code (e.g., 440300 = Shenzhen, 330200 = Ningbo)
                     └──────────────────────────── Digits 1–2: Registration Authority + Entity Type (91 = Market Supervision, Corporate Enterprise)
```

### Quick Red-Flag Checks on the USCC
- **Digits 1–2 (`91` vs. `92`):** `91` indicates a corporate limited liability company (`有限责任公司`); `92` indicates an individual sole proprietorship (`个体工商户`), which generally lacks independent export licensing and corporate liability structure for $10k+ OEM orders.
- **Digits 3–8 (City Code vs. Claimed Factory City):** If a sales rep claims "our Shenzhen factory" (`4403xx`) or "our Dongguan factory" (`4419xx`), verify whether the license region matches the actual workshop address or if it is a remote trading shell.

---

## 2. Public Registry Lookup on `gsxt.gov.cn` (NECIPS)

Query the supplier's 18-digit USCC or exact Chinese legal name on China's official **National Enterprise Credit Information Publicity System** (`https://www.gsxt.gov.cn`):

- [ ] **Registration Status (`登记状态`):** Must read **Active / Operating (`存续` or `在营`)**. Reject `注销` (deregistered) or `吊销` (revoked).
- [ ] **Business Scope (`经营范围`):** Look for genuine manufacturing verbs (`生产`, `制造`, `加工`, `组装`, `研发`). If the scope ONLY lists wholesale, sales, consulting, or import/export (`贸易`, `批发`, `销售`, `进出口`, `信息咨询`) with zero manufacturing wording, the entity is a **trading company or broker** (not a factory).
- [ ] **Registered Address (`住所`):** Cross-check whether the address is an industrial park / factory floor (`工业园`, `厂房`, `栋`) or a residential/virtual office suite (`商务秘书`, `集群注册`, `室`).
- [ ] **Operating Exceptions (`列入经营异常名录信息`):** Check for failure to file annual reports or unreachable registered address flags.
- [ ] **Serious Dishonest / Enforcement Lists (`严重违法失信` & Court Debtor Records):** Verify zero active asset freezes or unresolved judgment-debtor flags before wiring deposits.
- [ ] **Registered vs. Paid-In Capital (`注册资本` vs. `实缴资本`):** Under China's 2024 Company Law update, newly subscribed capital must be paid in within 5 years, but legacy inflated registered capital numbers (e.g., RMB 50M with RMB 0 paid-in) are common — inspect **insured employee headcount (`参保人数`)** from the annual report as a much stronger size indicator.

---

## 3. Basic Deposit Account Information (`基本存款账户信息`) & Beneficiary Bank Match

Invoice fraud, Business Email Compromise (BEC), and unauthorized trading-shell diversions almost always show up in the wire instructions.

- [ ] **Request the Official Bank Opening Record:** Ask the supplier for their stamped **`基本存款账户信息`** (Basic Deposit Account Information sheet issued by their mainland bank, which replaced the older `开户许可证` certificate) plus their **Customs/Export Foreign-Exchange Registration** if receiving USD directly.
- [ ] **Exact Legal Name Match:** The wire beneficiary name on the Proforma Invoice (PI) must match the **exact legal entity** on the verified business license (or its documented, co-owned Hong Kong export affiliate backed by a signed **Payment Authorization Letter** stamped with the mainland factory's official red corporate seal / `公章`).
- [ ] **Zero Personal / Unrelated Third-Party Accounts:** Never wire B2B production deposits to a salesperson's personal bank account, Western Union, or an unrelated "logistics partner" account without independent legal documentation.
- [ ] **Out-of-Band Callback Verification:** Before wiring the initial deposit — and **always** if bank details ever change mid-order — confirm the SWIFT code, account number, and beneficiary name via an independent voice/video call to a previously verified company phone number.

---

## 4. Physical / On-Site Verification Gate (Recommended for $10,000+ Orders)

Paper checks catch fake licenses and pure trading shells, but cannot confirm whether the factory actually owns the SMT/CNC/molding machinery on the floor or subcontracts your order to an unvetted basement workshop:

- [ ] Verify original framed business license on the factory wall matches the PDF sent by email.
- [ ] Inspect active production lines, serialized machinery, raw-material warehouse, and calibration stickers on QC test equipment.
- [ ] Confirm ISO 9001 / ISO 13485 / UL / RoHS / CE certificates directly with the issuing body's online registry using the certificate number (never rely solely on a PDF scan).

---

## Related Free Resources on SourcingAgencyInChina.com
- [0–100 China Supplier Risk Scorecard](https://sourcingagencyinchina.com/china-supplier-risk-scorecard)
- [China Supplier Audit Red Flags Checklist](https://sourcingagencyinchina.com/china-supplier-audit-red-flags-checklist)
- [China UL / ETL / CSA Certification Verification Guide](https://sourcingagencyinchina.com/china-ul-etl-csa-certification-verification-guide)
- [China On-Site Factory Audit Service](https://sourcingagencyinchina.com/china-factory-audit-service)
