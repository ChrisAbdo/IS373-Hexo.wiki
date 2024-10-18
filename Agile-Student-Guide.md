# Agile Notes

## 1
# 1.1 Epic 1 - Architecture Comparison + Acceptance Criteria

**Initiative:** As a user, I want to understand the architectural differences between Docker containers and Virtual Machines.

1.1.1 User Story 1  
As a user, I want to understand how Docker containers share the host OS kernel and how this contributes to their lightweight nature.

Acceptance Criteria:
- Information about Docker containers using a shared kernel is available.
- Explanation of how Docker containers are lightweight due to packaging only the application and its dependencies.

1.1.2 User Story 2  
As a user, I want to understand how Virtual Machines utilize a hypervisor and run a full operating system.

Acceptance Criteria:
- Information about VMs running on a hypervisor layer with their own complete OS is available.
- Explanation of how VMs differ from containers due to their full OS and increased overhead.

---

# 1.2 Epic 2 - Performance Comparison + Acceptance Criteria

**Initiative:** As a user, I want to compare the performance between Docker containers and Virtual Machines.

1.2.1 User Story 1  
As a user, I want to understand the benefits of Docker's faster startup times and efficient resource usage.

Acceptance Criteria:
- Information about Docker containers' near-instant startup times is provided.
- Details on how Docker containers consume fewer resources and allow for higher density on the host machine.

1.2.2 User Story 2  
As a user, I want to understand the performance drawbacks of Virtual Machines, such as longer boot times and higher resource consumption.

Acceptance Criteria:
- Information about VMs requiring longer boot times is available.
- Explanation of how VMs consume more resources compared to containers due to the need to run a full operating system.

==============
# 2.1 Epic 1 - WSL2 + Acceptance Criteria

**Initiative:** As a student, I want to access the WSL2 article and be able to navigate between the articles.

**2.1.1 User Story 1**

As a student, I want to be able to view the WSL2 article from the recent posts section to learn more about WSL2 and its importance.


**Acceptance Criteria:**
- [ ] The WSL2 article appears in the recent articles section
- [ ] Clicking the title redirects you to the WSL2 article.

**2.1.2 User Story 2**


As a student, I want to be able to go from this article to other articles in the recent section.

**Acceptance Criteria:**
- [ ] Other posts appear in the recent posts section
- [ ] Clicking a title will redirect to a different article

# 2.2 Epic 2 - Containerization + Acceptance Criteria

**Initiative:** As a student, I want to access the Containerization article and be able to navigate between the articles.

**2.2.1 User Story 1**


As a student, I want to be able to view the Containerization article from the recent posts section to learn more about Containerization and its importance.

**Acceptance Criteria:**
- [ ] The Containerization article appears in the recent articles section
- [ ] Clicking the title redirects you to the Containerization article.

**2.2.2 User Story 2**


As a student, I want to be able to go from this article to other articles in the recent section.

Acceptance Criteria:
- [ ] Other posts appear in the recent posts section
- [ ] Clicking a title will redirect to a different article


==============

## 3

### Objective:
Build a secure and functional user authentication system that allows users to register, verify their account, and log in to the platform, while ensuring database integrity and secure data handling.

---
---
### 3.1 Epic 1 - Kernel Navigation
---

### Title: 
**Kernel Articles Navigation**

### Description:
**As a student, I want to access and navigate between Kernel-related articles to learn about operating systems and core processes.**

### Tasks:

- [ ] Ensure the Kernel article is accessible from the recent posts section.

- [ ] Implement navigation links to move between Kernel-related articles smoothly.

- [ ] Validate functionality of links on both desktop and mobile platforms.

---
### 3.1.1 User Story 1 - Access Kernel Article from Recent Posts
---
### Title: 
**Access Kernel Article from Recent Posts**

### Description:
**As a student, I want to access the Kernel article from the recent posts section to learn about the operating system's core.**

### Acceptance Criteria:

- [ ] The "Kernel" article is visible in the recent posts section.

- [ ] Clicking the article link redirects the user to the Kernel article page.

- [ ] Ensure the recent posts section updates when new articles are added.

### Tasks:

- [ ] Make the "Kernel" article link visible in the recent posts section.

- [ ] Implement redirect functionality to the Kernel article page.

- [ ] Test the recent posts section for proper updates.

---
### 3.1.2 User Story 2 - Navigate Between Kernel Articles
---
### Title: 
**Navigate Between Kernel Articles**

### Description:
**As a student, I want to navigate between Kernel articles easily, moving from one topic to the next for a seamless learning experience.**

### Acceptance Criteria:

- [ ] Navigation links for the next ("Containerization") and previous ("Table of Contents") articles are visible at the bottom of the Kernel article page.

- [ ] Clicking the links moves the user between articles without errors.

- [ ] Ensure the links work across desktop and mobile devices.

### Tasks:

- [ ] Implement "Next" and "Previous" navigation links on the Kernel article page.

- [ ] Test navigation functionality for seamless transition between articles.

- [ ] Ensure cross-device compatibility for the navigation links.

---
### 3.2 Epic 2 - Virtualization Articles Navigation
---
### Title: 
**Virtualization Articles Navigation**

### Description:
**As a student, I want to access and navigate between articles on virtualization technology to understand virtual machines and their use in modern computing.**

### Tasks:

- [ ] Ensure the Virtualization article is listed in the recent posts section.
- [ ] Implement navigation links between articles on different virtualization topics.
- [ ] Validate the responsiveness of navigation links. 

---
### 3.2.1 User Story 1 - Access Virtualization Article from Recent Posts
---
### Title: 
**Access Virtualization Article from Recent Posts**

### Description:
**As a student, I want to access the Virtualization article from the recent posts section to learn about virtual machine technologies.**

### Acceptance Criteria:

- [ ] The "Virtualization" article is visible in the recent posts section.
- [ ] Clicking the article link redirects the user to the Virtualization article page.
- [ ] Ensure the recent posts section updates when new articles are published.

### Tasks:

- [ ] Make the "Virtualization" article link visible in recent posts.
- [ ] Implement redirect functionality to the Virtualization article page.
- [ ] Test the recent posts section for proper updates.

---
### 3.2.2 User Story 2 - Navigate Between Virtualization Articles
---
### Title: 
**Navigate Between Virtualization Articles**

### Description:
**As a student, I want to navigate between Virtualization-related articles to gain a deeper understanding of the technology.**

### Acceptance Criteria:

- [ ] Navigation links for the next ("Containerization") and previous ("Kernel Overview") articles are visible at the bottom of the Virtualization article page.
- [ ] Clicking the links moves the user between articles without errors.
- [ ] Ensure the navigation links work across all devices and screen sizes.

### Tasks:

- [ ] Implement "Next" and "Previous" navigation links on the Virtualization article page.
- [ ] Test navigation functionality to ensure seamless transitions.
- [ ] Ensure navigation links are responsive on both desktop and mobile devices.

---
## Initiative:  
This epic is part of a larger initiative to provide secure user management features, including login, registration, and password management, to enhance the user experience and platform security.