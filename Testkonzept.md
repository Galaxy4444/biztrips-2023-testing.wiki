# Rollen und Verantwortlichkeiten
@Martin | End-to-End Tests
@Jack | Unit Tests
@Liam | CI/CD Pipelines

# Testumgebung
**Unit Testing:** Jest
**Component Testing:** Cypress
**E2E Testing:**Cypress

# Test Cases
| **TestID** | **User Story**                                                        | **Erwartetes Ergebnis**                                                                                       |
|------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 1          | Ich als Benutzer kann alle Business Trips sehen                       | Es werden mir alle 3 Business Trips angezeigt.                                                               |
| 2          | Ich als Benutzer kann die Liste mit Business Trips nach Monat filtern | Im Februar werden alle 2 Business Trips angezeigt.                                                           |
| 3          | Ich als Benutzer kann einen Business Trip zu meiner Wishlist hinzufügen. | Wenn auf den "Add to Wishlist"-Button gedrückt wird, wird der Business Trip auf der Wishlist ersichtlich.    |
| 4          | Ich als Benutzer kann einen Business Trip aus meiner Wishlist entfernen. | Wenn der "delete Item"-Button gedrückt wird, dann wird der Business Trip aus der Wishlist entfernt.          |
| 5          | Ich als Benutzer kann alle Business Trips aus meiner Wishlist entfernen. | Wenn der "empty wishlist"-Button gedrückt wird, dann werden alle Business Trips aus der Wishlist entfernt.   |
| 6          | Ich als Benutzer kann jeden Business Trip nur einmal in die Wishlist packen. | Wenn ein Business Trip bereits auf der Wishlist enthalten ist, dann wird bei erneutem Drücken des "Add to Wishlist"-Buttons eine Fehlermeldung angezeigt. |

