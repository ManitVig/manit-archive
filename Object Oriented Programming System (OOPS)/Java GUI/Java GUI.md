---
title: Java GUI Applets and Swing
parent: Object Oriented Programming System (OOPS)
nav_order: 13
---

# Java GUI: Applets and Swing

## Motivation

Command-line programs communicate mainly through text input and output. A GUI adds windows, visual controls, and event-driven interaction, so the program must respond to user actions while remaining responsive. The GUI framework's event model and threading rules explain how components are organized and updated safely.

## 1. GUI Concepts

A **graphical user interface (GUI)** lets users interact through visual components such as windows, buttons, labels, and text fields. A GUI toolkit supplies components, containers, layout managers, and event mechanisms. A program typically waits for events and responds through listener callbacks rather than repeatedly polling for input.

## 2. Applets: Historical Syllabus Topic

A Java **applet** was a small program hosted by a browser plug-in or applet viewer. Classic applets commonly extended `java.applet.Applet`; Swing-based examples used `javax.swing.JApplet`. The traditional lifecycle callbacks were:

1. `init()` — initialize the applet once after loading.
2. `start()` — begin or resume activity when the applet becomes active.
3. `paint(Graphics)` — draw visual content when requested by the host.
4. `stop()` — suspend activity when the host deactivates it.
5. `destroy()` — release resources before unloading.

Lifecycle callbacks were controlled by the hosting environment, not called as ordinary application entry points. Applets had a sandbox/security model and restrictions intended to limit access to local resources. Applets are obsolete technology. Browser plug-in support was removed from major browsers, applet deployment was removed from the JDK in JDK 11, and the `java.applet` API (including `Applet` and `javax.swing.JApplet`) was removed in JDK 26. The lifecycle names below are historical syllabus content and cannot be used to build or run an applet with current JDKs.

## 3. Swing Toolkit

**Swing** is a Java desktop GUI toolkit in `javax.swing`. It provides lightweight components built on the Java Foundation Classes. Common elements:

- `JFrame`: top-level application window.
- `JPanel`: general-purpose container.
- `JLabel`: display text or images.
- `JButton`: clickable command control.
- `JTextField` / `JTextArea`: text input/display.
- Layout managers: arrange components and adapt to resizing.
- Event listeners: receive actions such as button clicks.

Components form a containment hierarchy. A container's layout manager determines placement; avoid relying on fixed pixel coordinates for ordinary interfaces. The look and feel can vary, while component behavior is mediated by the Swing API.

## 4. Event-Driven Programming

In event-driven programming, the GUI framework waits for input and dispatches an event to registered listeners. A listener should perform a short action or start background work; a long computation on the GUI event thread prevents repainting and interaction, making the application appear frozen.

## 5. Event Dispatch Thread (EDT)

Swing is generally not thread-safe. Create and update Swing components on the **Event Dispatch Thread** (EDT). `SwingUtilities.invokeLater` schedules GUI initialization on that thread. Long-running work belongs on a worker thread (for example `SwingWorker`); results that update components must be delivered back to the EDT.

```java
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.SwingUtilities;

public class HelloSwing {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Example");
            JButton button = new JButton("Click");

            button.addActionListener(event -> {
                button.setText("Clicked");
            });

            frame.add(button);
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
        });
    }
}
```

`pack()` sizes the window based on preferred component sizes and layout. Setting the close operation defines what happens when the user closes the window. The listener is an event handler; it is called by the framework when the action occurs.

## 6. GUI Design Principles

- Separate presentation from application logic where practical.
- Choose a layout manager appropriate to the content.
- Give controls meaningful labels and accessible behavior.
- Keep event handlers short and responsive.
- Handle errors visibly and safely; do not silently ignore failures.
- Ensure worker threads do not directly mutate Swing components.
- Release non-GUI resources explicitly (for example, close files and sockets).

## 7. C++ Context

C++ has no single GUI toolkit mandated by the language standard. GUI programs commonly use external frameworks or operating-system APIs. The Java applet/Swing unit is therefore Java-focused; the OOP concepts of classes, composition, and event callbacks remain applicable across languages.

## 8. Current Status and Scope

Applets are obsolete technology. Swing remains part of Java's desktop GUI APIs, though toolkit choice depends on the application and deployment context. For this course, learn applet lifecycle terminology if included in examinations and focus practical Swing understanding on component hierarchy, layout, event handling, and EDT rules.

## References

- Oracle Java documentation, Swing tutorials and API documentation: https://docs.oracle.com/javase/tutorial/uiswing/
- Oracle JDK 11 Migration Guide, removal of applet deployment technologies: https://docs.oracle.com/en/java/javase/11/migrate/
- Oracle JDK 26 Migration Guide, removed APIs (`java.applet`, `Applet`, and `JApplet`): https://docs.oracle.com/en/java/javase/26/migrate/removed-apis.html

Applets are historical syllabus material and should not be used for new browser-delivered applications.
