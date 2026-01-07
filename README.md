# Remote-Manage-Interface-Task-Manager
A client-server task manager using Java RMI, Swing GUI, and serialization for persistent storage.
# Java RMI Task Manager
A distributed task management system using Java RMI for client-server communication. The server manages a list of "Task" objects (representing people with name, age, height, weight, identity), persists data via serialization, and exposes methods for CRUD operations. The client features a Swing GUI with add, delete, edit buttons and a text area display.

## Features
- Remote method invocation (RMI) for client-server interaction.
- Swing GUI for client-side operations.
- Data persistence using object serialization (to `DATA.ser`).
- Basic error handling and input validation.

## Project Structure
- `ServerMain.java`: Starts the RMI server and binds the TaskManager.
- `ClientGUI.java`: Swing-based client with GUI for managing tasks.
- `TaskManager.java`: Server implementation (singleton) handling task list and persistence.
- `Task.java`: Serializable data model for tasks.
- `RemoteManage.java`: RMI interface defining remote methods.

## How to Run
1. Compile all `.java` files: `javac *.java`.
2. Start the server: `java ServerMain`.
3. Start the client: `java ClientGUI`.
4. Use the GUI to add/edit/delete tasks (identity as unique ID).
   - Server persists data in `DATA.ser`.

**Note**: Run on localhost; for remote, update RMI URLs. Requires Java 8+.

## Future Improvements
- Add authentication or multi-user support.
- Use a database instead of serialization.
- Improve GUI with tables instead of text area.
- Handle concurrent access.
## License
MIT License.
Academic project by WeiXiang, 2025.
