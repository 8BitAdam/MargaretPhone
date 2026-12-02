## AI Use Notice

This project was made with assistance from **Google Gemini** and **ChatGPT**.

If you copy, share, or redistribute this project, you must include this AI Use Notice in the accompanying README or other project documentation. Do not remove this notice when sharing the project.

---

# Margaret's Phone

A simple, accessibility-focused phone interface prototype designed to make common tasks easier to find and use. The interface uses large controls, clear labels, high-contrast focus indicators, and optional read-aloud support.

## Features

- **Home screen** with large navigation buttons and at-a-glance information.
- **Call Family** contact list with the ability to add contacts and start an in-app simulated call screen.
- **Messages & Photos** with sample family messages, read-aloud support, photo selection, and local photo upload.
- **Calendar** for viewing sample events and adding reminders.
- **Today's Tasks** for adding tasks and marking them complete.
- **Help Me Understand** with plain-language explanations for pasted messages, example messages, a sound test, and shortcuts to family photos.
- **Accessibility controls** for extra-large text and browser-based text-to-speech.

## Getting Started

1. Download or copy `margaret-phone-professional.html`.
2. Open the file in a modern web browser.
3. No installation, account, server, or build process is required for basic use.

For the best experience, use a current version of Chrome, Edge, Firefox, or Safari. An internet connection is used to load Tailwind CSS and the Atkinson Hyperlegible font. Some styling or typography may be different when offline.

## How to Use

### Home

Select one of the large buttons to open a section. Use the return-to-home control within a section to go back.

### Call Family

View the saved contact list or add a contact with a name, relationship, and phone number. Selecting a contact opens a simulated call screen. The speakerphone control changes the interface state, and **End Call** closes the screen.

**Important:** Calls are simulated inside the webpage. The app does not place telephone calls, connect to a phone network, or contact the listed person.

### Messages & Photos

Review the sample messages and photos. Message text can be read aloud. You can choose a sample photo or upload an image from your device, then use the page's sharing flow.

**Important:** The sharing flow is part of the local prototype. It does not send messages or photos to family members or any external service.

### Calendar

Review the example calendar entries and add a reminder by selecting a day, entering a time and title, and optionally adding a note.

### Today's Tasks

Add tasks and mark them complete using the task controls.

### Help Me Understand

Paste a message into the text box or load one of the examples. The page uses simple keyword-based rules to produce a plain-language explanation. It is not an AI service and does not verify whether a message is genuine.

Treat the explanation as a basic aid, not a security, medical, or financial determination. If a message asks for money, passwords, verification codes, or urgent action, verify it through a trusted contact or the organization's official contact information.

## Data and Privacy

- The app stores contacts, messages, calendar entries, tasks, and the text-size preference in the browser's **local storage** under the key `margaret_easy_phone_v2`.
- Data is stored in the browser profile on the device. It is not automatically synchronized between devices.
- Clearing the browser's site data, using a different browser/profile, or resetting the demo can remove saved information.
- Uploaded photos may be stored as data URLs in the browser's local storage. Large images may exceed the browser's storage quota.
- The page does not include a server-side account system or cloud backup.
- Do not use this prototype to store sensitive personal, medical, or financial information.

To clear saved app data, use the app's reset option if available in the interface, or clear this page's site data in your browser settings. Clearing site data may also remove other locally stored information for the same site/origin.

## Accessibility

The interface includes:

- Large buttons and readable text.
- Atkinson Hyperlegible font when it can be loaded.
- Visible keyboard-focus outlines.
- A normal / extra-large text setting.
- Browser speech synthesis for reading screen content and selected messages aloud.
- Reduced-motion support for users whose operating system requests it.

Read-aloud voices and availability depend on the browser, operating system, and installed system voices. The app does not provide its own recorded voice.

## Technical Notes

- **Format:** Single-file HTML application.
- **UI styling:** Tailwind CSS loaded from the Tailwind CDN, with additional custom CSS.
- **Typography:** Atkinson Hyperlegible loaded from Google Fonts.
- **Application logic:** Vanilla JavaScript.
- **Persistence:** Browser `localStorage`.
- **Read aloud:** Web Speech API (`speechSynthesis`).
- **No backend:** There is no server API, database, authentication, or network-based messaging/calling implementation.

Because the page loads Tailwind CSS and the font from external services, a network connection is needed for those resources unless they are replaced with locally hosted copies.

## Customization

The main sample content is defined in the JavaScript `DEFAULT_DATA` object near the beginning of the script. It includes the initial contacts, messages, calendar events, and tasks.

The local-storage key is defined as:

```js
const STORAGE_KEY = 'margaret_easy_phone_v2';
```

To change the default content, edit `DEFAULT_DATA`. Existing browser data may override those defaults, so clear the app's saved local data when you need to test the updated defaults.

## Project Status

This is a standalone front-end prototype. It demonstrates an accessible, simplified phone-like interface; it is not a replacement for a real phone application or a production communications service.
