# Use Case Diagram for User Profile System

## Actors
- **User**

## Use Cases
1. **View Profile**
2. **Edit Profile**
3. **Update Avatar**
4. **Save Changes**
5. **Cancel Edit**

## Associations
- User -> View Profile
- User -> Edit Profile
- User -> Update Avatar
- User -> Save Changes
- User -> Cancel Edit

## Diagram


           +--------------------------------------------------------+
           |                      User Profile System               |
           |                                                        |
           | +-----------------------------------------------+      |
           | |                User                           |      |
           | |                                               |      |
           | |  +---------------------+                      |      |
           | |  | Use Cases:          |                      |      |
           | |  | 1. View Profile     |                      |      |
           | |  | 2. Edit Profile     |                      |      |
           | |  | 3. Update Avatar    |                      |      |
           | |  | 4. Save Changes     |                      |      |
           | |  | 5. Cancel Edit      |                      |      |
           | |  +---------------------+                      |      |
           | +-----------------------------------------------+      |
           |                                                        |
           +--------------------------------------------------------+



### Detailed Use Cases

#### 1. View Profile
- **Actor:** User
- **Description:** The user can view their profile information, including their avatar, username, bio, contact info, and skills.
- **Precondition:** The user is on the profile page.
- **Postcondition:** The profile information is displayed.

#### 2. Edit Profile
- **Actor:** User
- **Description:** The user clicks the "Edit Profile" button to open the edit form.
- **Precondition:** The user is on the profile page.
- **Postcondition:** The edit form is displayed with the current profile information populated in the form fields.

#### 3. Update Avatar
- **Actor:** User
- **Description:** The user clicks on the avatar and selects a new image file to update the avatar.
- **Precondition:** The user is on the profile page or the edit form is open.
- **Postcondition:** The selected image is displayed as the new avatar.

#### 4. Save Changes
- **Actor:** User
- **Description:** The user fills out the form with new information and clicks the "Save" button to update their profile.
- **Precondition:** The edit form is open, and the user has entered valid data.
- **Postcondition:** The profile information is updated, and the updated information is displayed on the profile page.

#### 5. Cancel Edit
- **Actor:** User
- **Description:** The user clicks the "Cancel" button to discard any changes and close the edit form.
- **Precondition:** The edit form is open.
- **Postcondition:** The edit form is closed without saving any changes.
