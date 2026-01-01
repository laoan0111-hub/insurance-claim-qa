# Insurance Claim System – Manual Test Cases

## TC-CLAIM-001
**Title:** Submit insurance claim with valid data  
**Precondition:**  
- User has a valid insurance policy  
- User is logged in  

**Test Steps:**  
1. Open Claim Submission page  
2. Enter valid policy number  
3. Enter incident date within coverage period  
4. Enter claim amount within policy limit  
5. Upload required documents  
6. Click "Submit"  

**Expected Result:**  
- Claim is submitted successfully  
- Confirmation message is displayed  
- Claim status is set to "Submitted"  

---

## TC-CLAIM-002
**Title:** Submit claim with missing mandatory fields  

**Test Steps:**  
1. Open Claim Submission page  
2. Leave policy number empty  
3. Click "Submit"  

**Expected Result:**  
- Validation error message is displayed  
- Claim is not submitted  

---

## TC-CLAIM-003
**Title:** Submit claim with invalid policy number  

**Test Steps:**  
1. Open Claim Submission page  
2. Enter invalid policy number  
3. Click "Submit"  

**Expected Result:**  
- Error message indicates invalid policy number  
- Claim is not created  

---

## TC-CLAIM-004
**Title:** Submit claim with incident date outside coverage period  

**Test Steps:**  
1. Enter valid policy number  
2. Enter incident date before policy start date  
3. Click "Submit"  

**Expected Result:**  
- Claim is rejected  
- Error message explains coverage issue  

---

## TC-CLAIM-005
**Title:** Submit claim exceeding coverage limit  

**Test Steps:**  
1. Enter valid policy number  
2. Enter claim amount exceeding policy limit  
3. Click "Submit"  

**Expected Result:**  
- Claim is rejected  
- Error message indicates coverage limit exceeded  

---

## TC-CLAIM-006
**Title:** Verify claim status after submission  

**Test Steps:**  
1. Open Claim Details page  

**Expected Result:**  
- Claim status is "Submitted"  

---

## TC-CLAIM-007
**Title:** Approve a submitted claim  

**Precondition:**  
- Admin user is logged in  

**Test Steps:**  
1. Open Admin Review page  
2. Select submitted claim  
3. Click "Approve"  

**Expected Result:**  
- Claim status changes to "Approved"  

---

## TC-CLAIM-008
**Title:** Reject a submitted claim  

**Test Steps:**  
1. Open Admin Review page  
2. Select submitted claim  
3. Click "Reject"  
4. Enter rejection reason  

**Expected Result:**  
- Claim status changes to "Rejected"  

---

## TC-CLAIM-009
**Title:** Verify user notification after approval  

**Expected Result:**  
- User receives approval notification  

---

## TC-CLAIM-010
**Title:** Verify user notification after rejection  

**Expected Result:**  
- User receives rejection notification  
