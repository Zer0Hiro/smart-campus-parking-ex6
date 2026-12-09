# Smart Campus Parking - Exercise 6

JavaFX 25 client for the Smart Campus Parking system. It talks to the server through braude-ocsf-plus without blocking the UI thread.

## Team
* **Student 1:** Dmitry Chybisov
* **Student 2:** Tomer Pine
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## Architecture
* **Layers 1-2 (`ocsf.*`, `braude-ocsf-plus`):** the communication framework, left unchanged. `EnhancedClient.sendRequest` returns a `CompletableFuture`, and server pushes arrive through `onPush`.
* **Layer 3 (`parking-common`):** `Serializable` DTO records (`ParkingSpotDTO`, `ReserveSpotRequest`, `ReleaseSpotRequest`) and `MessageType`.
* **Layer 3 (`parking-server` + MySQL 8):** `SmartCampusServer` with `JdbcParkingSpotRepository`. Reservations use optimistic locking (`WHERE version = ?`).
* **Layer 4 (`parking-client`):** follows the ECB pattern.
  * **Boundary:** `ParkingBoardController` with `parking-board.fxml`.
  * **Control:** `ParkingClientService`.
  * **Entity:** `ParkingSpotDTO`.

  The controller never imports `java.sql` or `ocsf.*`.

## What we implemented
* **TODO 1:** `subscribeZoneAsync` and `releaseSpotAsync` return the future from `client.sendRequest` and never call `.get()`.
* **TODO 2:** `loadZoneAsync` fills the table and the counters inside `Platform.runLater`.
* **TODO 3:** server pushes arrive on the `OCSF-ClientReader` thread, so `wirePushListener` now hands each update to the FX thread with `Platform.runLater`. Before the fix, test03 failed with "THREADING BUG DETECTED".
* **TODO 4a:** Reserve and Release run asynchronously.
  * OK updates the row.
  * CONFLICT shows a warning and quietly reloads the zone.
  * Any other status shows an error.
* **TODO 4b:** closing the window calls `service.disconnect()`, so the server drops the client from its zone groups right away.
* **TODO 5:** `test05_serverCrashUpdatesBadgeAndDisablesButtons`, generated with AI and then trimmed. It stops a temporary server on port 5572 and checks that the badge reads "Disconnected" and both action buttons are disabled.

## Build and run
1. Start MySQL with `docker compose up -d`. It listens on port 3307 and loads `sql/schema.sql` on first start. To use your own MySQL instead, run `sql/schema.sql` on it and point `DB_URL` at it.
2. Set the database connection for the server and its tests:
   ```
   DB_URL=jdbc:mysql://localhost:3307/smart_campus_parking?serverTimezone=Asia/Jerusalem&useSSL=false&allowPublicKeyRetrieval=true
   DB_USER=root
   DB_PASSWORD=root
   ```
   The shared IntelliJ run configuration "All Tests" already sets these.
3. Open `pom.xml` in IntelliJ IDEA with JDK 25 and sync the Maven projects.
4. Run the tests, either with "All Tests" in IntelliJ or with `mvn test`.
5. Run the live demo:
   * Start `SmartCampusServer` (port 5555).
   * Start two copies of `ParkingGuiLauncher`, with arguments `localhost 5555 S-1001` and `localhost 5555 S-2002`.

## Test results (13/13)
- [x] `OcsfPlusFrameworkTest` 1/1
- [x] `ParkingServerIntegrationTest` 5/5
- [x] `ParkingClientServiceTest` 2/2
- [x] `ParkingBoardControllerTest` 5/5, including the AI-generated test05

Screenshots are in `docs/screenshots/`.
