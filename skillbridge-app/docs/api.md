# 📌 API List – Skill Bridge (Milestone 1)

| Module               | Method & Endpoint                     | Description                              | Body / Params                                              | Notes                     |
|----------------------|----------------------------------------|------------------------------------------|------------------------------------------------------------|---------------------------|
| **Authentication**   | POST `/api/auth/register/volunteer`    | Create new volunteer account             | { firstName, lastName, username, email, password, confirmPassword } | Public                    |
|                      | POST `/api/auth/register/ngo`          | Create new NGO account                   | { ngoName, email, darpanId, state, district, ngoType, sector, password, confirmPassword } | Public                    |
|                      | POST `/api/auth/login`                 | User login (Volunteer / NGO)             | { emailOrUserId, password }                                | Public                    |
|                      | POST `/api/auth/logout`                | Logout current session                    | –                                                          | Requires auth token       |
|                      | POST `/api/auth/forgot-password`       | Send reset link / OTP                     | { email }                                                  | Public                    |
|                      | POST `/api/auth/reset-password`        | Reset password using OTP/token            | { email, newPassword, confirmPassword, token }             | Public                    |
| **User Profile**     | GET `/api/users/me`                     | Fetch logged-in user profile             | –                                                          | Requires auth token       |
|                      | PUT `/api/users/me`                     | Update profile details                    | Fields to update                                           | Requires auth token       |
| **Volunteer Specific**| GET `/api/volunteers`                  | Get all volunteers                        | –                                                          | Admin / NGO access only   |
| **NGO Specific**     | GET `/api/ngos`                         | Get all NGOs list                         | –                                                          | Public                    |
|                      | GET `/api/ngos/{id}`                    | Get NGO details by ID                      | Path param: `id`                                          | Public                    |
