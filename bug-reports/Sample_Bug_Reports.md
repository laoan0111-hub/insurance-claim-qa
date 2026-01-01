# Sample Bug Reports

## BUG-001
**Title:** Claim submitted without mandatory policy number  
**Severity:** High  

**Steps to Reproduce:**  
1. Open Claim Submission page  
2. Leave policy number empty  
3. Click "Submit"  

**Expected Result:**  
- Validation error displayed  

**Actual Result:**  
- Claim submitted successfully  

---

## BUG-002
**Title:** Claim amount exceeds coverage limit but is accepted  
**Severity:** High  

**Steps to Reproduce:**  
1. Enter valid policy number  
2. Enter claim amount exceeding policy limit  
3. Submit claim  

**Expected Result:**  
- Claim rejected  

**Actual Result:**  
- Claim accepted  

---

## BUG-003
**Title:** Claim status not updated after approval  
**Severity:** Medium  

**Steps to Reproduce:**  
1. Admin approves a submitted claim  
2. Open Claim Details page  

**Expected Result:**  
- Status is "Approved"  

**Actual Result:**  
- Status remains "Submitted"  
