\documentclass[a4paper,12pt]{article}
\usepackage{graphicx}
\usepackage{caption}
\usepackage{geometry}
\geometry{margin=1in}

\begin{document}

\section{System Architecture}

\subsection{High-Level Architecture}
\begin{figure}[h!]
    \centering
    \includegraphics[width=\textwidth]{High-Level Architecture.png}
    \caption{High-Level Architecture of the system.}
\end{figure}

Our project consists of a front-end and a back-end, and some functions depend on external services (Stable Diffusion, Notifee, etc.). Page views are implemented in Kotlin with Retrofit for HTTP communication with the API server. The backend server is deployed on AWS EC2 instances mainly using FastAPI and PostgreSQL (Docker image). AWS S3 is used for storing images. The inference server is used for generating images using Stable Diffusion, which is served by NVIDIA Triton inference server and Kubernetes.

\subsection{MVC Diagram}
\begin{figure}[h!]
    \centering
    \includegraphics[width=0.9\textwidth]{Spire-mvc.png}
    \caption{MVC diagram of the system.}
\end{figure}

The above diagram is the MVC diagram. Our project follows the MVC design pattern and exchanges JSON data between Android views and server models via API endpoints.

\section{Class Diagrams and Data Models}

\subsection{Android Class Diagram}
\begin{figure}[h!]
    \centering
    \includegraphics[width=\textwidth]{Frontend Class Diagrams.png}
    \caption{Android class diagram depicting relationships and dependencies.}
\end{figure}

The following class diagram depicts relationships and dependencies of activities, fragments, and data classes of the Android project. Activities and fragments covered with dotted lines imply an internal architecture including UI and data layers. The \texttt{UserDetail} class is a child class of \texttt{User}, including more detailed information of a specific user, whereas \texttt{User} includes only username and small profile image. This separation efficiently reduces data size when retrieving post or comment data.

\subsection{Backend Class Diagram}
\begin{figure}[h!]
    \centering
    \includegraphics[width=\textwidth]{backend Class Diagrams.png}
    \caption{Backend class diagram illustrating the server-side structure.}
\end{figure}

The overall backend structure consists of router, service, repository, schema, models, and utils. The router directs HTTP requests to appropriate handlers, defining endpoints and methods. The service layer contains business logic for each API, and the repository helps the service layer interact with databases, handling data storage and retrieval. The schema defines valid request and response formats. The model defines the structure of the object-relational database. Lastly, utils include helper functions for tasks like AWS connection and token generation. Each component plays a distinct role, contributing to a well-organized, maintainable backend system.

\end{document}
