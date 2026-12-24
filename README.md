# WEEK 3 — FLUTTER VISUAL DEBUGGING CHALLENGE (VERSION 2)

**09131306 Mobile Application Program Development**  
**Mode:** Online / Individual / Self-paced (3 hours)  
**Project:** `flutter_debugging_challenge`  
**Allowed widgets:** `StatelessWidget`, `MaterialApp`, `Scaffold`, `AppBar`, `Text`, `Icon`, `CircleAvatar`, `Container`, `Padding`, `SizedBox`, `Row`, `Column`, `Expanded`, `SingleChildScrollView`, `ElevatedButton`, and related styling properties.  
**Not needed:** `StatefulWidget`, `setState()`, APIs, database, or navigation.

## Why do the screens look so bad?

**This is intentional.** All four programs should compile and launch, but the interfaces have clear, deliberate **visual and layout bugs**. Your task is not to replace the screen with AI-generated code. Inspect the existing widgets, identify the wrong properties or missing layout wrappers, improve them, and explain your decisions.

## Part A: Download and open

1. Open the GitHub repository link shared by your instructor: **[INSTRUCTOR_REPOSITORY_URL]**.
2. Click **Code → Download ZIP** or clone the repository.
3. Extract the folder and open **`flutter_debugging_challenge`** (the folder containing `pubspec.yaml`) in VS Code.
4. Open Terminal → New Terminal. Run:

```bash
flutter create .
flutter pub get
flutter run -d chrome
```

The starter repository includes the important Dart and configuration files. `flutter create .` generates missing platform folders. If asked to overwrite an existing Dart file, keep the provided challenge file.

## Part B: Switch between the four screens

Open `lib/main.dart`. Only **one** application class should be inside `runApp(...)` at a time:

```dart
runApp(const Challenge1ProfileApp());
```

Change `Challenge1ProfileApp` to any of the following, and **hot restart** or rerun the app:

- `Challenge2CoursesApp`
- `Challenge3ScheduleApp`
- `Challenge4DashboardApp`

**Keep all 4 Dart files. Do not create separate Flutter projects.**

## Part C: Fix these visible UI problems

### CHALLENGE 1 — Student Profile (5 marks)
**The screen is currently ugly on purpose.** Correct ALL the following:

- [ ] Background should be **white or very light grey**, not bright yellow.
- [ ] The AppBar title should be **centered**, with readable white text.
- [ ] Add enough outer padding (**20 logical pixels** suggested).
- [ ] Profile avatar should be larger (**radius 40**) and use an indigo/blue theme rather than red.
- [ ] Name: **20–22 px, bold, dark text**. Student ID: **14 px, grey**. Program: **14–16 px**.
- [ ] Add clear vertical gaps (**8–16 px**) between profile elements.
- [ ] Improve **About Me**: wrap content with a pleasant `Container`, background color, internal padding (**16 px**), and rounded corners (**12 px**).
- [ ] Make the button readable and consistent with the blue/indigo theme.

**Check:** The profile should appear balanced, not crowded at the top-right corner.

### CHALLENGE 2 — Course Cards (5 marks)
**Notice that the items look like loose text and icons instead of cards.**

- [ ] Heading `Enrolled Courses` must be **left-aligned**, **22 px bold**, dark text.
- [ ] Outer padding: **20 px**; gap below heading: **20–24 px**.
- [ ] Put each course **icon + title + code** inside its own rounded `Container` (you must **add these Container widgets yourself**).
- [ ] Give all 3 cards **matching backgrounds**, **internal padding**, and **radius 12**.
- [ ] **One icon is red while the others are indigo.** Find it and make the icon colors consistent.
- [ ] Card contents should be **centered vertically and horizontally**.
- [ ] Use `Expanded` where appropriate so the three cards share available width.
- [ ] Format `Total Courses: 3` clearly and make the bottom button readable.

**Check:** Cards are the same visual size, colors are consistent, and no screen overflow appears at roughly 390 logical-pixel width.

### CHALLENGE 3 — Weekly Schedule (5 marks)
**The timetable is cramped, uneven, and can overflow on a narrow screen.**

- [ ] Make the Monday heading **left-aligned**, **22 px bold**.
- [ ] Use **20 px outer padding** and **16–20 px** vertical gaps.
- [ ] Restyle the two timetable rows as matching rounded `Container` cards with a light background and padding.
- [ ] Use consistent clock icon color and sizing.
- [ ] Fix the **long course-title overflow** on a narrow browser/phone width. Hint: `Expanded`, `maxLines`, `TextOverflow.ellipsis`, or a nested `Column`.
- [ ] Ensure the time and course title remain readable.
- [ ] Restyle the Tuesday message using normal font size and neutral color.

**Check:** The app displays without yellow/black overflow stripes at around 390 logical-pixel width.

### CHALLENGE 4 — University Dashboard (5 marks)
**This screen combines multiple visual mistakes.**

- [ ] Change the green background to **white or pale blue**.
- [ ] Center the AppBar title and keep a consistent indigo theme.
- [ ] Welcome title: **22 px bold**; subtitle: **14–16 px**.
- [ ] Add **20 px outer padding** and consistent vertical gaps.
- [ ] All four service items must become **separate rounded Container cards** with matching sizes; add missing wrappers yourself.
- [ ] **One service icon is red.** Find it and match the other icons.
- [ ] Make icon sizes **28–32 px** and labels **12–14 px**.
- [ ] Replace the bright orange announcement background with a subtle, readable card.
- [ ] Give the two buttons consistent styling and **readable text contrast**.

**Check:** The dashboard looks like one coherent application, not unrelated blocks.

## Part D: Evidence and reporting

For **each screen**, provide:
1. A **before** screenshot (showing at least one original problem).
2. An **after** screenshot (showing your corrected UI).
3. An entry in `DEBUG_REPORT.md` with: (a) problem, (b) widget/property changed, (c) why the fix works.
4. For Challenge 3, capture a narrow-width screenshot without overflow.

You may use official Flutter documentation or an AI assistant for guidance, but you must disclose AI use and explain **your own** corrections. Screenshots or unexplained copied code alone are insufficient.

## Part E: Upload your corrected project to your OWN public GitHub repository

1. Go to https://github.com/new and create a new **Public** repository: `flutter-week3-debugging-YOURID`.
2. If you downloaded a ZIP, open the corrected folder in VS Code Terminal and run:

```bash
git init
git add .
git commit -m "Fix four Flutter UI debugging challenges"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

If you **cloned** the instructor repository, check `git remote -v`, then use `git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git` before pushing. Do not push to the instructor's repository.

3. Verify that your public repository shows all four files, `lib/main.dart`, `DEBUG_REPORT.md`, and `screenshots/`.
4. Submit the public repository URL to D-Learn. Do **not** upload `.dart_tool/`, `build/`, credentials, or private personal data.

## Marking (20 marks)

| Challenge | Marks |
|---|---:|
| 1. Student Profile | 5 |
| 2. Course Cards | 5 |
| 3. Weekly Schedule | 5 |
| 4. University Dashboard | 5 |
| **Total** | **20** |

**Across every challenge:** 3 marks for functional visual fixes, 1 mark for meaningful before/after evidence and explanation, 1 mark for well-organized source code and complete public GitHub submission. Instructor may verify one random modification in the next onsite class.

## Documentation

- Flutter layout: https://docs.flutter.dev/ui/layout
- Flutter constraints: https://docs.flutter.dev/ui/layout/constraints
- GitHub: https://docs.github.com/
