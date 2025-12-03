# Data Model: Docusaurus Landing Page

This feature involves a static site and does not require a complex data model. Any data displayed on the landing page will be directly embedded in the React components or fetched from external, pre-existing APIs (which are out of scope for this feature).

## Key Entities

- **Page Content**: Represents the textual and media elements displayed on the landing page. Attributes include headings, paragraphs, images, links, and potentially embedded components.
  - *Attributes*: `text (string)`, `imageUrl (string, optional)`, `linkUrl (string, optional)`, `componentType (string, optional)`
- **Figma Design Reference**: The external design document that dictates the visual and structural requirements of the landing page.
  - *Attributes*: `url (string)`, `version (string, optional)`, `lastUpdated (date, optional)`