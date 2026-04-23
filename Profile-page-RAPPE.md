## No css/Jave script test:

The profile page works correctly without CSS and JavaScript. 
All content is visible and readable in its plain HTML form. This confirms that the page is built with progressive enhancement in mind.

<img width="350" height="250" alt="Screenshot 2026-03-05 at 22 37 33" src="https://github.com/user-attachments/assets/249bff5c-e55d-46d1-9f9b-b6567b72ba65" />


### No Jave Script:

<img width="350" height="250" alt="Screenshot 2026-03-05 at 22 33 35" src="https://github.com/user-attachments/assets/ad15e99e-2bf6-43ea-bdec-15b79b7a34e4" />

<hr>

## Screen reader:
The screen reader test revealed issues with the current implementation. The profile information section is not fully accessible. 
Needs to be fixed.

https://github.com/user-attachments/assets/7c1bec36-78c0-4b97-8405-cc44f2a72580


<hr>

## Tab test:

The tab navigation test showed that keyboard navigation is not working as expected. Focus states are not clearly visible when tabbing through interactive elements like links and buttons. This makes it difficult for keyboard-only users to navigate the page.

https://github.com/user-attachments/assets/9b489269-bd53-4b9f-bd35-19b18c06d2a9



<hr>

## Lighthoues test:

### Desktop: The page scores well on desktop.

<img width="350" height="200" alt="Screenshot 2026-03-05 at 18 34 00" src="https://github.com/user-attachments/assets/94340cd1-13ad-41fd-9c27-ff212317dcdf" />

### mobile:
The mobile Lighthouse scores show issues with performance and accessibility that need attention.

<img width="350" height="200" alt="Screenshot 2026-03-05 at 18 47 33" src="https://github.com/user-attachments/assets/6b5ef28f-f39f-4841-b45b-ebb2ba2c885b" />
<img width="350" height="200" alt="Screenshot 2026-03-05 at 18 47 39" src="https://github.com/user-attachments/assets/85750dcf-e997-41f1-8280-c7b4f0c23f45" />
<img width="350" height="200" alt="Screenshot 2026-03-05 at 18 47 51" src="https://github.com/user-attachments/assets/30941808-34d1-4d0e-b1ee-4943f6f3886b" />
<img width="350" height="200" alt="Screenshot 2026-03-05 at 18 48 06" src="https://github.com/user-attachments/assets/86bac6b7-67df-4097-9c90-d64a99f5d68d" />


<hr>

## Data loading and fail stats:
The data loads correctly from the Directus API. When the server is offline, the profile card shows "unknown" as a fallback, which is the expected behavior.

<img width="350" height="262" alt="Screenshot 2026-03-05 at 18 13 32" src="https://github.com/user-attachments/assets/244bdd18-ad55-4523-b982-ef729229ab7c" />
<img width="350" height="262" alt="Screenshot 2026-03-05 at 18 29 41" src="https://github.com/user-attachments/assets/8f92dd73-652e-42c0-81ec-4a13cf0a0de1" />

<hr>

## User test
[In this issue](https://github.com/fdnd-agency/footguard/issues/331), I made the user test.





<hr> 

## progressive enhancement:
For now, there is nothing need js to work in the profile page. If I add something later I will check again 
but I will check if it is working on old devices and old browther.


