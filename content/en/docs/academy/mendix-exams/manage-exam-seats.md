---
title: "Managing Exam Seats"
url: /academy/purchasing-exams/manage-exam-seats/
weight: 10
description: "Describes how an exam admin in an organization can manage exam seats."
aliases:
    - /community-tools/purchasing-exams/manage-exam-seats/
---

## Introduction

Your organization can place bulk orders for Mendix certification exam seats. When Mendix processes an order, it designates an exam admin for that order.

After Mendix processes the order, the designated exam admin receives an email and a notification to manage the order. The exam admin can oversee the order details and allocate the purchased exam seats to individuals in the organization. People who receive an exam seat get free access to take the exam.

This how-to explains how to manage exam seats as an exam admin.

## Prerequisites

To manage exam seats, you must have a Mendix account and be an exam admin.

## Inviting Students to Take an Exam

1. Go to the [Exam Administration Overview](https://academy.mendix.com/link/examadmin) page of Mendix Academy to administer exams.

    Under **Available Exams**, you can see the remaining seats for each order and exam type.

    {{< figure src="/attachments/community-tools/order-exams-in-bulk/manage-exam-seats/overview.png" alt="Exam Administration Overview page with the Remaining Seats column highlighted under Available Exams" >}}

2. Click **Invite Student**.

    The **Add Student** dialog box opens.

3. Enter the email addresses of the students you want to invite. If you enter multiple email addresses, separate them with commas.

4. Click **Add to Invite**.

    To add more students, click **Add More Students**.

5. Set an expiry date for the invitation. 

    {{< figure src="/attachments/community-tools/order-exams-in-bulk/manage-exam-seats/expiry-date.png" alt="Invite Student page with the Expiry Date field highlighted" >}}

    {{% alert color="info" %}}The student must register for the exam before the expiry date. If the student does not register before the expiry date, the seat is added to **Remaining Seats** and can be reassigned.{{% /alert %}}

6. Click **Send Invites**.

    The students receive an email with a link to the exam registration page.

The invitations are now visible under **Invited Students**.

## Checking the Status of an Invitation

In the **Invited Students** section, you can check the status of the invitations you sent.

{{< figure src="/attachments/community-tools/order-exams-in-bulk/manage-exam-seats/invited-students.png" alt="Invited Students table showing a student with the NOT ACCEPTED YET status and Remind Student and Withdraw Invite actions" >}}

An invitation can have one of the following statuses:

* **NOT ACCEPTED YET** – The student has not accepted the invitation. You can still [remind the student](#remind-student) or [withdraw the invitation](#withdraw-invitation).
* **REGISTERED** – The student has registered but has not yet completed the exam.
* **UNDISCLOSED** – The student has taken the exam but has not shared the result. A student can choose not to share the result with the exam admin when they register for the exam.
* **CERTIFIED** – The student has passed the exam and is certified.
* **FAILED** – The student has taken the exam and failed.

### Reminding Students to Accept an Invitation {#remind-student}

If a student has not accepted the invitation, click **Remind Student** to send a reminder email that encourages them to register for the exam.

### Withdrawing an Invitation {#withdraw-invitation}

To withdraw an invitation that has not been accepted, click **Withdraw Invite**.
