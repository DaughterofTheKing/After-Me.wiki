## Introduction

Before developing an Android application, it helps to understand who will use it, what problem it solves, and how users will move through its screens. App design connects these requirements to a layout that can be tested before coding begins.

## 1. Identify Users and Requirements

Start by identifying the target audience and the tasks they need to complete. Consider who will use the app, when and where they will use it, and what difficulties they might encounter.

**After Me example:** The app serves individuals organizing important information and trusted people who may need emergency instructions. These users have different needs, so the design must support both entering information and finding it quickly.

## 2. Understand UI and UX

- **User interface (UI):** The buttons, text, menus, and screens people interact with.
- **User experience (UX):** How easily and successfully people complete tasks.
- **Visual hierarchy:** Arranging information so important options are noticed first.
- **Accessibility:** Using readable text, clear labels, and controls that people with different abilities can use.
- **Consistency:** Keeping navigation and controls predictable across screens.

A visually appealing screen is not necessarily easy to use. Good design considers both appearance and functionality.

## 3. Create a Wireframe

A wireframe is a simple sketch of an application's layout. It shows where important information and controls will appear without requiring finished graphics or working code.

To create one:

1. List the application's main tasks.
2. Sketch the screens needed to complete those tasks.
3. Add buttons, labels, and navigation options.
4. Check whether each screen has a clear purpose.
5. Compare alternative layouts before choosing one.

**After Me example:** The dashboard includes My Information, Trusted Contacts, and Emergency Instructions. Comparing a hand-drawn sketch with a Justinmind wireframe helped evaluate whether simplifying the navigation would make these sections easier to locate.

**Figure 1. Initial hand-drawn wireframe:** Shows the original dashboard with three main sections, navigation icons, and a menu.

<img width="350" alt="AfterMe_sketch" src="https://github.com/user-attachments/assets/eb3fc094-230a-4973-9263-819dc9becb97" />

**Figure 2. Revised Justinmind wireframe:** Simplifies the dashboard by emphasizing three main buttons and reducing unnecessary navigation options, making important information easier to locate.

<img width="500" alt="AfterMe_Dashboard_Wireframe_D3" src="https://github.com/user-attachments/assets/a17611e9-a00f-484e-8954-1566ac8e8ec8" />

## 4. Plan Navigation and User Feedback



A user flow describes the steps someone follows to complete a task. For example:

**Dashboard → Trusted Contacts → Select Contact → View Contact Details**

Each step should be understandable. Users should know what happens when they select a button, how to return to the previous screen, and how to correct a mistake. Google's conversation design guidance emphasizes clear interactions, consistent language, and recovery from errors.

## 5. Test and Improve the Design

A wireframe should be evaluated before development continues.

1. Give someone unfamiliar with the app a realistic task.
2. Ask them to complete it without instructions.
3. Observe confusing labels, unnecessary steps, and navigation mistakes.
4. Collect feedback and revise the wireframe.
5. Test the revised design again.

**After Me example:** Ask a participant to find an emergency contact. Record whether they succeed, how many steps they take, and whether they need help. This provides evidence for improving the design rather than relying only on the developer's opinion.

## 6. Move from Design to Development

Once the layout and navigation are clear, developers can begin implementing screens in Android Studio. XML defines the layout of a traditional Android Views interface, while Java can manage actions such as responding to button selections. Testing continues as features are added.

For applications involving sensitive information, privacy, secure access, and data protection must also be considered during design.

## References

Google. (2024). *Welcome to conversation design.* Google for Developers. https://developers.google.com/assistant/conversation-design/welcome

Mockplus. (n.d.). *The beginner's guide to Android app design.* https://www.mockplus.com/blog/post/android-app-design