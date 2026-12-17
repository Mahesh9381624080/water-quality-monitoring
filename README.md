# Water Quality Monitoring & Analysis Platform

## 1. Introduction

Water is one of the most important natural resources required for human life, agriculture, and industries. Maintaining good water quality is essential for protecting public health and the environment.

The **Water Quality Monitoring & Analysis Platform** is a web-based application developed to monitor, analyze, and manage water-quality information. It allows users to enter water-sample details such as pH, Turbidity, Total Dissolved Solids (TDS), Temperature, sampling location, and water source.

The system automatically calculates the Water Quality Index (WQI) based on the entered parameters and classifies water quality into four categories: Excellent, Good, Moderate, and Poor.

The application also provides user registration, login, sample history, dashboard, and analytics facilities. It stores water-sample records in a MongoDB database, making information easier to access and manage.

## 2. Objectives

The main objectives of this project are:

1. To develop a simple and user-friendly water-quality monitoring system.
2. To collect important water parameters such as pH, Turbidity, TDS, and Temperature.
3. To calculate the Water Quality Index (WQI) automatically.
4. To classify water quality as Excellent, Good, Moderate, or Poor.
5. To reduce manual calculation errors.
6. To securely store water-sample records in MongoDB.
7. To provide user registration and login using JWT authentication.
8. To display water-quality information through dashboards and analytics.
9. To maintain historical water-sample records for future reference.
10. To provide an efficient digital solution for water-quality assessment.

## 3. Features

- **User Registration:** Allows new users to create an account.
- **Secure Login:** Provides authentication using JWT.
- **Water Sample Entry:** Allows users to enter water-quality details.
- **WQI Calculation:** Automatically calculates the Water Quality Index.
- **Quality Classification:** Displays Excellent, Good, Moderate, or Poor status.
- **Dashboard:** Displays important water-quality information.
- **Sample History:** Maintains previously entered water-sample records.
- **Analytics:** Helps users review and understand water-quality information.
- **Database Storage:** Stores user and water-sample details in MongoDB.
- **Responsive Interface:** Provides a user-friendly web interface.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend development and build tool |
| Node.js | Backend runtime environment |
| Express.js | Backend API development |
| MongoDB | Database management |
| Axios | Frontend and backend communication |
| REST API | Data communication |
| JWT | User authentication |
| Bootstrap | Responsive user interface |
| CSS | Styling and layout |
| Docker Desktop | Running MongoDB locally |

## 5. Water Quality Classification

The system classifies water quality based on the calculated WQI score.

| WQI Score | Water Quality |
|---|---|
| 85–100 | Excellent |
| 70–84 | Good |
| 50–69 | Moderate |
| Below 50 | Poor |

## 6. Conclusion

The Water Quality Monitoring & Analysis Platform provides a simple and efficient way to monitor and analyze water quality. It reduces manual calculations, improves record management, and provides quick water-quality results.

This project demonstrates how modern web technologies can be used to develop a digital water-quality monitoring solution.

## 7. Future Enhancements

- Integration with IoT water-quality sensors.
- Real-time water-quality monitoring.
- Advanced data visualization.
- PDF report generation.
- Email and SMS notifications.
- Machine learning-based water-quality prediction.
