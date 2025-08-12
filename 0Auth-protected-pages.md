Select pages can be protected via Auth0. The following must be completed to protect a page type:

- Inherit from the Auth0ProtectedPageAbstract mixin
- Create a Auth0 access role snippet (snippets -> Auth0 access roles)
- Add the corresponding user role via Auth0 admin and assign users that role
- On the specific page admin, check the box for Auth0 protected
<img width="421" height="124" alt="image" src="https://github.com/user-attachments/assets/ec7de559-39b3-442e-9dee-c420dea91889" />
