# SnapEase — Microsoft Store submission pack

**Listing language:** English (United States), en-US  
**Submission type:** First public release  
**Current package version:** 1.0.0.0  
**Package target:** Windows Desktop, x64

This document is a copy guide for Partner Center. Copy only the field values, not the Markdown headings or explanatory notes.

## 1. Package identity

| Partner Center field | Verified value |
|---|---|
| Product name | SnapEase |
| Store product ID | 9P2T3S7JRB76 |
| Package identity name | RPPPL.SnapEase |
| Publisher subject | CN=F9AA80DF-AB03-4709-8318-6F94E72B1C0E |
| Publisher display name | RPP_PL |
| Package version in current manifest | 1.0.0.0 |
| Default package language | en-US |
| Device family | Windows.Desktop |
| Architecture | x64 |
| Minimum OS version | 10.0.19041.0 (Windows 10 version 2004) |
| Manifest maximum tested OS | 10.0.26100.0 |

These values were read from Packaging/Set-StoreIdentity.ps1 and Packaging/Package.appxmanifest. Check that the reserved Product identity in Partner Center shows the same values before uploading a package.

## 2. Properties

### Categories

- Primary category: Photo + video
- Subcategory: None
- Optional secondary category: Productivity
- Product type: App, not a game

### Privacy and customer contact

**Privacy policy:** A privacy policy is required for this Desktop Bridge app. Use the complete text in PRIVACY-POLICY.md. Partner Center supports entering policy text directly. The GitHub repository is private, so do not use a private GitHub URL as a public policy link.

**Personal-information question:** Distinguish access from collection. SnapEase can access screen content or a clipboard image when the user explicitly captures or pastes it, and that content could contain personal information. If the question asks whether the app accesses or processes information that may be personal, answer Yes and explain that processing is local. If the question asks whether the developer collects, receives or transmits that information, answer No: the app has no developer-operated upload or analytics service.

**Website:** Leave blank unless a public SnapEase website exists.

**Support contact:** This field is optional for a non-Xbox Windows app but recommended. If available, enter a monitored support email address or public support URL. Do not submit a placeholder. Microsoft does not provide app-specific support to customers.

### Product declarations

| Declaration | Recommended setting | Reason |
|---|---|---|
| Purchases outside Microsoft Store commerce | Yes / checked | SnapEase has no purchases and does not use Microsoft Store commerce; Microsoft instructs apps that do not use Microsoft Commerce to check this declaration. |
| Tested to meet accessibility guidelines | No / unchecked for this release | Automated UI checks exist, but a full Narrator, high-contrast, Magnifier and assistive-technology validation has not been completed. |
| Pen and ink input | No / unchecked | The editor is pointer-based and does not declare a dedicated Windows Ink workflow. |
| Generative AI features | No / unchecked | No generative AI feature is included. |
| Game-related declarations | Not applicable | SnapEase is a desktop utility. |

Keep both default-on declarations checked: customers can install to alternate or removable drives, and Windows can include app data in automatic OneDrive backups. These are Partner Center defaults; uncheck them only if you deliberately want to restrict those behaviors.

### System requirements

- Minimum OS: Windows 10 version 2004, build 19041, or later.
- Architecture: x64.
- Additional hardware requirements: leave blank.
- No special camera, microphone, GPU, DirectX level or external peripheral is required.

The project targets Windows 10 build 19041 and is tested by CI on hosted Windows runners. The README notes that Windows 11 has been manually tested; Windows 10 and mixed-DPI configurations have not been comprehensively manually verified.

## 3. Store listing — English (United States)

### Product name

> SnapEase

### Short description

Recommended copy; under 270 characters:

> Paste an image or capture your screen, then refine it with editable text, clear annotations, blur and crop—all saved locally.

### Description

Required plain-text field. Do not add HTML, Markdown, code fences or URLs.

SnapEase is a practical screenshot editor for moments when a picture needs one more explanation. Capture an area, a window or your main screen—or paste an image you have already copied from another Windows app—and move straight into the editor.

Make the important detail easy to see. Draw arrows and boxes, add text that remains editable while the image is open, soften an area with blur, or crop away everything outside the part you want to keep. Text can be selected, moved, resized, recolored, rewritten and removed; undo and redo help you refine the result.

Each successful capture is saved as a PNG in your chosen folder. A small preview lets you open the image in the editor without interrupting the next task. Recent screenshots make earlier work easy to reopen. You can copy the finished image, save another PNG, or pass it to a Windows sharing destination when you choose.

SnapEase works on your Windows PC. It does not require a SnapEase account or a cloud service. Captures, pasted images, annotations and preferences are processed locally. Clipboard copying and sharing are controlled by your settings and actions.

Use SnapEase for support replies, bug reports, visual feedback, quick explanations and annotated images that need to stay understandable after they leave your screen.

### Product features

Add each as a separate feature. Keep each below the Partner Center limit of 200 characters.

1. Capture an area, a window, or the full main screen.
2. Paste an image from the Windows clipboard.
3. Add editable text, arrows and rectangular callouts.
4. Move, resize, recolor, rewrite or remove text annotations.
5. Blur details and crop an image to its useful content.
6. Save PNG captures locally and reopen recent screenshots.

### What's new in this version

For the first submission, leave this field blank. Use it for customer-facing release notes on later updates.

### Keywords

Use up to seven unique relevant terms or phrases:

> screenshot editor, paste image, editable annotations, screen capture, blur screenshot, crop image, visual feedback

Do not add prices, promotional claims or competing product names.

### Supplemental listing fields

| Field | Value |
|---|---|
| Short title | Leave blank; this is not an Xbox listing. |
| Sort title | Leave blank unless you need an alternate spelling for search. |
| Voice title | Leave blank; this is not an Xbox listing. |
| Additional system requirements | Leave blank. |
| Additional license terms | Leave blank; the package includes the MIT license and third-party notices. |

**Copyright and trademark text:**

> Copyright © 2026 SnipCanvas contributors. SnapEase source code and original artwork are licensed under the MIT License.

The developer display name should match the PublisherDisplayName in the package manifest.

### Desktop screenshots

Upload four genuine PNG screenshots from the actual release build. Partner Center requires at least one desktop screenshot and recommends four. Desktop screenshots must be at least 1366 × 768 pixels, no more than 50 MB each, and up to 10 desktop screenshots may be included.

Recommended order and captions:

1. **Home screen and Paste image** — Show the capture choices and the option to bring an image into SnapEase from the Windows clipboard.
2. **Editor with arrows, boxes and editable text** — Show a screenshot being explained with movable text and clear visual callouts.
3. **Editing a text annotation** — Show text selected in the editor with controls for changing its wording, size and color.
4. **Blur, crop and recent screenshots** — Show how an image can be refined and how previous captures can be reopened.

Use synthetic, non-personal sample content. Screenshots must depict the current product, not mock-ups. Avoid private notifications, personal messages and promotional overlays. Keep the important interface in the upper two-thirds of the image.

### Store logo assets

Run assets/build-icons.ps1 on Windows before building the MSIX package. The script generates the package images under Packaging/Images:

- StoreLogo.png
- Square150x150Logo.png
- Square44x44Logo.png

These are package assets referenced by the manifest. If Partner Center separately requests optional Store logo images, use the actual SnapEase artwork and the dimensions shown in the portal. Do not rename an image of the wrong dimensions.

Trailers and extra promotional artwork are optional; leave them out if genuine product footage is not available.

## 4. Submission options

### Publishing choice

For a first release, recommended: **Don't publish this submission until I select Publish now**. This places publication on hold after certification so the result can be reviewed and the release can be coordinated. After certification passes and the listing is checked, select Publish now when ready.

If immediate publication after successful certification is intended, choose the automatic publishing option instead. To schedule a release date, choose Start publishing this submission on and specify a date and time at least 24 hours in the future. Microsoft notes that certification or publishing delays can make the actual Store availability later than the selected time.

### Notes for certification

Paste this into the Notes for certification field:

Hello certification team,

Thank you for reviewing SnapEase. This is a local Windows screenshot and image-annotation utility. It does not require an account, sign-in, network service or test credentials.

Suggested test path:

1. Launch SnapEase from the Start menu. The home screen presents Area, Window and Full screen capture choices.
2. Select Area and capture a harmless test region. A capture is saved as a PNG in the configured screenshot folder; a small preview appears.
3. Open the preview or choose a recent screenshot to enter the editor.
4. Choose Text, click the image and add a short label. Select the text to move or edit it. Try an Arrow or Box, and optionally Crop or Blur. Undo and Redo are available.
5. On the home screen, choose Paste an image from clipboard after copying a test image in another app. This opens the copied image in the editor without taking a screen capture.
6. Use Copy or Save to verify the edited image output. No message is sent automatically.

The Print Screen shortcut is configurable in Settings. If the Windows Snipping Tool or another utility owns the default key on the test device, the capture buttons in the app remain available; the shortcut can be changed in Settings.

Sharing integrations are optional. If tested, they pass the image to a Windows sharing destination or open a draft or web destination for the user to complete. SnapEase does not choose a recipient or send a message on the user's behalf. Please use synthetic test content.

Package details: x64 Windows Desktop, minimum OS version 10.0.19041.0. No login, backend, subscription, advertising or third-party account is required.

Thank you.

### Restricted capability justification

The current manifest declares only one restricted capability: runFullTrust. If Partner Center requests a justification, use this text:

SnapEase is a WPF desktop application packaged with the MSIX Desktop Bridge. Its application entry point is Windows.FullTrustApplication, so the package declares runFullTrust as required for a packaged full-trust desktop process.

The capability is used only to run the ordinary desktop application under the signed-in user's standard account. The application uses Windows desktop APIs for its documented functions: showing the WPF interface and system-tray icon, registering the user's chosen global capture hotkey, enumerating visible windows for a user-initiated window capture, invoking Windows Graphics Capture for the selected window, accessing the clipboard when the user chooses Paste or Copy (and for the configured automatic-copy option), and reading and writing screenshot PNG files in the user's configured folders.

SnapEase does not request administrator elevation, install a driver or Windows service, intercept arbitrary keyboard input, record keystrokes, or run a background monitoring service. It does not send captured images to a developer-operated server. The user chooses what to capture or paste and where to save or share it.

No other restricted capability is declared in the current Package.appxmanifest.

### Notification audience

The Partner Center account owner is notified automatically. Add the account's Developer or Manager members who should receive certification and publishing notifications.

## 5. Final pre-submission checklist

- [ ] Verify the reserved product name, Store ID, package identity name and publisher against Product identity in Partner Center.
- [ ] Run assets/build-icons.ps1 on Windows so Packaging/Images contains the logo files referenced by the manifest.
- [ ] Upload the newest .msixupload produced by the latest successful SnapEase MSIX workflow.
- [ ] Confirm x64 architecture, Windows.Desktop target and package version.
- [ ] Upload four current desktop PNG screenshots and captions.
- [ ] Enter the privacy policy from PRIVACY-POLICY.md directly in Partner Center, or host it at a public URL first.
- [ ] Consider adding a monitored support email or public support URL (recommended, but optional for a non-Xbox Windows app).
- [ ] Complete the IARC age-rating questionnaire truthfully; do not guess a rating from this document.
- [ ] Review the final listing preview before certification submission.
- [ ] Keep publication on hold until you are ready to release.

The source repository is private. Its GitHub file links are not suitable as customer-facing website, support or privacy-policy URLs. Use the direct privacy-policy text option in Partner Center, and use a real public support contact.

## 6. Product-accuracy notes

SnapEase can paste an image from the clipboard, but it does not continuously monitor clipboard contents. Automatic clipboard copying is user-configurable. The blur tool is a visual editing effect and must not be marketed as guaranteed secure redaction. Sharing actions hand the image to a Windows or user-selected destination; SnapEase does not choose recipients or send messages automatically.

## 7. Microsoft references

- Create an MSIX app submission: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/create-app-submission
- Enter MSIX app properties: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/enter-app-properties
- Store listings and text-field limits: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/add-and-edit-store-listing-info
- Screenshots and image requirements: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/screenshots-and-images
- Submission options and certification notes: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/manage-submission-options
- Microsoft Store policies: https://learn.microsoft.com/en-us/windows/apps/publish/store-policies
