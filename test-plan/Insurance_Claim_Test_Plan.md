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
**Precondition:**  
- User is logged in  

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
**Precondition:**  
- User is logged in  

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
**Precondition:**  
- User has an active policy  

**Test Steps:**  
1. Open Claim Submission page  
2. Enter valid policy number  
3. Enter incident date before policy start date  
4. Click "Submit"  

**Expected Result:**  
- System rejects the claim  
- Error message explains coverage period issue  

---

## TC-CLAIM-005
**Title:** Submit claim exceeding policy coverage limit  
**Precondition:**  
- User has policy with coverage limit of $10,000  

**Test Steps:**  
1. Open Claim Submission page  
2. Enter valid policy number  
3. Enter claim amount of $10,001  
4. Click "Submit"  

**Expected Result:**  
- Claim is rejected  
- Error message indicates coverage limit exceeded  

---

## TC-CLAIM-006
**Title:** Verify initial claim status after submission  
**Precondition:**  
- Claim has been submitted successfully  

**Test Steps:**  
1. Open Claim Details page  

**Expected Result:**  
- Claim status is displayed as "Submitted"  

---

## TC-CLAIM-007
**Title:** Approve a submitted claim  
**Precondition:**  
- Claim status is "Submitted"  
- Admin user is logged in  

**Test Steps:**  
1. Open Admin Claim Review page  
2. Select a submitted claim  
3. Click "Approve"  

**Expected Result:**  
- Claim status changes to "Approved"  
- Approval date is recorded  

---

## TC-CLAIM-008
**Title:** Reject a submitted claim with invalid documents  
**Precondition:**  
- Claim status is "Submitted"  
- Admin user is logged in  

**Test Steps:**  
1. Open Admin Claim Review page  
2. Select a submitted claim  
3. Click "Reject"  
4. Enter rejection reason  
5. Confirm action  

**Expected Result:**  
- Claim status changes to "Rejected"  
- Rejection reason is saved  

---

## TC-CLAIM-009
**Title:** Verify user notification after claim approval  
**Precondition:**  
- Claim status is "Approved"  

**Test Steps:**  
1. Open user notifications  

**Expected Result:**  
- User receives approval notification  

---

## TC-CLAIM-010
**Title:** Verify user notification after claim rejection  
**Precondition:**  
- Claim status is "Rejected"  

**Test Steps:**  
1. Open user notifications  

**Expected Result:**  
- User receives rejection notification  
