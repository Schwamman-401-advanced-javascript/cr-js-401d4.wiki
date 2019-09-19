## Data Modelling
The data model is a representation of 3 things:
1. Data objects
2. The associations between different data objects
3. The rules.

Using a data model improves consistency in its implementation and ensures the quality of the data.

### Types of Models
#### 1. Conceptual - defines WHAT the system will contain
The primary purpose is to establish the entities, their attributes, and their relationships.
+ **Entity:** A real-world thing
+ **Attribute:** Characteristics or properties of an entity
+ **Relationship:** Dependency or association between two entities

For example, in the Bus Mall we had a book entity that had attributes such as the author, title, isbn, etc.
#### 2. Logical - defines HOW the system will be implemented
The Logical model adds further details such as structure of the data elements and more specifics on how they relate. For example, all data attributes will be assigned data types (int, string, etc.) at this stage. Logical models will also normally incorporate data normalization. A DBSM (database management system) is not defined at this point. 
#### 3. Physical - defines HOW the system will be implemented using a specific DBSM 
The physical model is a close abstraction of how the database can actually be implemented to help generate the schema. The model is created with a specific DBSM. All columns/attributes should have exact data types and lengths and Primary/Foreign keys, views, indexes, access profiles, and authorizations, etc. should all be defined.