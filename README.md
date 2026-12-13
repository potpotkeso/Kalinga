# Pawmily — Flutter Frontend Recreation

This is a **frontend-only Flutter recreation** of the uploaded Django project's user interface. It does **not** connect to Django, REST APIs, a server database, image upload services, or a real authentication service. Local accounts, reports, organization applications, adoption inquiries, and adoption applications use on-device `shared_preferences` storage where implemented; they are not synchronized between devices.

## Recreated UI

### Authentication / account
- Role selection: Users, Rescue Organization, Administrator
- Login per role
- User and organization registration
- Password reset request, sent, confirm, and complete states
- Account settings
- Change password

### Users dashboard
- Home dashboard and stats
- My rescue reports
- Report a stray form
- Mock location/map panel
- Rescue tracking
- Browse rescued animals
- Saved animals
- Adoption interest/inquiries and mock conversation
- Adoption applications with applicant details, reference numbers, status tracking, and admin review
- Announcements
- Notifications

### Rescue Organization dashboard
- Overview / rescue activity
- Incoming and all reports
- Mock report location map
- Rescued animal management
- Add/edit animal dialog
- Adoption inquiries and conversation
- Announcements: active, archived, post new
- Notifications

### Administrator dashboard
- Overview and metrics
- Mock monthly activity chart
- User management
- Rescue organization management
- Report management
- Animal management
- Announcements overview
- Admin notifications
- Audit logs

## Design carried over from Django templates
- Warm cream background and dark brown sidebar
- Amber, sage, teal, blue, gold, and red status accents
- Rounded cards and compact badges
- 256px desktop sidebar
- Responsive drawer navigation on smaller screens
- Role-specific information architecture from the Django templates

## Running it

The environment used to recreate this UI did not contain the Flutter SDK, so platform runner folders were not generated here. On a computer with Flutter installed:

```bash
cd pawsitive_connect_flutter
flutter create --platforms=android,web,windows .
flutter pub get
flutter analyze
flutter test
flutter run
```

If `flutter create` asks to update existing files, keep the provided `lib/` source and `pubspec.yaml` from this package.

## Mock authentication

No credentials are validated. Select a role, enter any username/password, and tap **Login**. The role selection determines which dashboard opens.

## Backend integration later

Dashboard records are stored locally on the device and created through the app’s registration, reporting, rescue, and adoption flows.

Adoption applications are persisted locally on the current device and can be reviewed in the Admin dashboard's **Adoption Applications** section. Approving an application marks the associated pet unavailable in the app. This local-only flow is suitable for the frontend demo, but production use requires shared server-side storage and authorization so applicants and administrators see consistent records across devices. Pet records currently use the existing species illustrations because no pet photo files are included in this project.

The user report form stores its street, barangay, city, coordinates, contact number, and animal details in the local report repository. These fields are not sent to a server yet; the Django model migration and create-report endpoint must be updated in the separate backend project.
