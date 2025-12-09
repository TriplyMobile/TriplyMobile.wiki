# Tech Stack

This page outlines the technology stack chosen for our project, explaining the rationale behind each choice.

---

## Frontend: Mobile App

**Framework:** [React Native](https://reactnative.dev/)

**Why?**
- **Cross-platform:** Write once, deploy on both iOS and Android.
- **Community & Ecosystem:** Widely adopted, with a rich ecosystem of libraries and tools.
- **Performance:** Near-native performance with a large talent pool available.

---

## Backend

**Platform:** [Firebase](https://firebase.google.com/)
**Database:** [Firestore](https://firebase.google.com/products/firestore)

**Why?**
- **All-in-one Solution:** Provides authentication, real-time database, hosting, and APIs out of the box.
- **Scalability:** Easily scales with our user base.
- **Integration:** Seamless integration with React Native and other Google services.

---

## Future: AI Service

**Framework:** [FastAPI](https://fastapi.tiangolo.com/)
**Language:** Python

**Why?**
- **Performance:** FastAPI is one of the fastest Python frameworks for building APIs.
- **Ease of Use:** Simple to develop, test, and deploy machine learning models.
- **Flexibility:** Can be deployed independently and integrated with Firebase as needed.

---

**Note:** The AI service will be developed as a separate microservice to ensure modularity and scalability.
