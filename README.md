# TryHackMe Walkthrough: TryHeartMe

* **Name:** Allysha Maisarah Binti Zakaria
* **ID:** 52215226181
* **Group / Class:** L01-B01
* **Room Name:** TryHeartMe (Web / Easy *Love at First Breach 2026*)
* **Target Application:** TryHeartMe Valentines Shop (`http://10.49.150.251:5000`)
* **Attacker Machine:** TryHackMe AttackBox (`10.49.158.131`)
* **Vulnerability Exploited:** Insecure JWT Handling / Client-Side Claim Tampering (Role & Credits)

---

## Executive Summary

**TryHeartMe** is a web hacking challenge hosted by TryHackMe in its Love at First Breach 2026 campaign. The vulnerable website, which is an online Valentine’s gifts store, uses a self-signed JSON Web Token called `tryheartme_jwt` saved in a browser cookie `HttpOnly: false` to handle authorization roles and credits. An attacker can exploit this issue using a token manipulation technique on claims such as role and credits, thus gaining admin privileges and buying the exclusive **ValenFlag** product

### Captured Flag
* **Flag:** `THM{v4l3nt1n3_jwt_c00k13_t4mp3r_4dm1n_sh0p}`

---

## Step-by-Step Walkthrough

### Step 1: Start the Lab Environment & Access the Target
1. **Environment Setup:** Launch the **TryHeartMe** room on TryHackMe and start both the **AttackBox** (`10.49.158.131`) and the target **Lab Machine** (`10.49.150.251`).
2. **Objective:** Review the Task 1 briefing from Chief Inspector Valentine, find a way to unlock and purchase the hidden **ValenFlag** item inside the TryHeartMe Valentines Shop (`http://10.49.150.251:5000`).

![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture11.jpg)

---

### Step 2: Sign In & Inspect the Session Token (JWT)
1. **Authentication:** Open `http://10.49.150.251:5000` in the AttackBox browser and register or sign into a standard user account (`anonymous@gmail.com`), which starts with `0` credits.
2. **Cookie Inspection:** Open the browser's **Developer Tools** (`F12` or `Ctrl + Shift + I`) and navigate to the **Storage** (or **Application**) tab under **Cookies** for `http://10.49.150.251:5000`.

![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture12.jpg)

4. **Token Discovery:** Locate the `tryheartme_jwt` cookie. Notably, its `HttpOnly` flag is set to `false`, allowing client-side inspection and tampering.
5. **Payload Analysis:** Copy the JWT string and decode it using a JWT debugger/decoder tool to inspect the active claims:

```json
{
  "email": "anonymous@gmail.com",
  "role": "user",
  "credits": 0,
  "iat": 1795762671,
  "theme": "valentine"
}
```
![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture13.jpg)
---

### Step 3: Tamper with the JWT Claims for Privilege Escalation & Credits
1. **Privilege & Balance Modification:** Inside the JWT editor, modify the payload claims to elevate the account's permissions from `"user"` to `"admin"` and increase the `"credits"` balance from `0` to `1000` (or higher):

```json
{
  "email": "anonymous@gmail.com",
  "role": "admin",
  "credits": 1000,
  "iat": 1795762671,
  "theme": "valentine"
}
```
![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture14.jpg)

2. **Token Replacement:** Copy the newly encoded JWT string and overwrite the existing `tryheartme_jwt` cookie value inside the browser's **Storage** tab.

---

### Step 4: Access Admin Features & Purchase ValenFlag
1. **Session Refresh:** Reload the TryHeartMe Valentines Shop page (`http://10.49.150.251:5000`).
2. **Verification:** Because the backend fails to properly verify the JWT signature, the tampered token is accepted:
   * The top navigation bar now exposes the **Admin** tab alongside **Account** and **Logout**.
   * The user's credit balance updates to reflect the forged amount.
   * Restricted **Staff** / hidden shop items become visible in the catalog.

     ![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture15.jpg)
     
3. **Item Purchase:** Select the hidden **ValenFlag** item (priced at `777 credits`) and complete the checkout process to generate an order receipt.

---

### Step 5: Retrieve the Flag & Complete the Room
1. **Flag Extraction:** On the **Receipt** page under the **Voucher** section (`ValenFlag redeemed`), copy the flag:
   ```text
   THM{v4l3nt1n3_jwt_c00k13_t4mp3r_4dm1n_sh0p}
   ```
   ![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture16.jpg)
   
3. **Submission:** Return to the TryHeartMe room page on TryHackMe, paste the flag into the **"What is the flag?"** field, and click **Check** to complete the room.

![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture17.jpg)
![image alt](https://github.com/sharah02/TryHackMe-Walkthrough-TryHeartMe/blob/fae487cb228cf1567586d3ca10887e8396d1c623/Picture18.jpg)

---

## Security Takeaways & Remediation

1. **Enforce Strict Server-Side JWT Signature Verification:** Always cryptographically verify the signature server-side using a strong secret or key pair before trusting any claims that a token might have.
2. **Store Sensitive State Server-Side:** Any critical authorization states that need to be checked should come from a server-side database and not be trusted based on what a client-side token might claim.
3. **Secure Cookie Attributes:** The cookie attribute `HttpOnly` needs to be set to `true`, which will ensure that scripts on the client side cannot access and alter cookies through the DOM.
