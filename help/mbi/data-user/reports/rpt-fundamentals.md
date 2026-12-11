---
title: Verwenden eines Berichts
description: Verwenden Sie Commerce Intelligence-Berichte, um geschäftliche Fragen zu beantworten, von der Verfolgung des monatlichen Umsatzes im Vergleich zum Vorjahr bis zur Messung der Kampagnenakquisitionskosten.
exl-id: 94d4db27-0e06-4066-9c03-036b109d2d9b
role: Admin, Developer, User
feature: Commerce Tables, Data Warehouse Manager, Reports, Data Integration
TQID: 'https://experienceleague.adobe.com/e-QGaopbnpaXeP94RbjiD3SVKUcFutb-37ClyKValk8'
product_v2:
  - id: cc9c1b69-d771-4a04-84d3-df2e3989418f
    internal-label: Commerce Intelligence
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: b0c4e988-b173-423f-88d4-345071a0bce8
    internal-label: Data Warehouse Manager
  - id: 5d2a63cb-5675-5572-9de5-bc904157ef45
    internal-label: Commerce Tables
  - id: f842eedf-96a8-52c7-891d-4e56f7441a7e
    internal-label: Reports
  - id: 4d217dbe-2c9a-5839-94d7-471fd31623b7
    internal-label: Data Integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: fdbaf74705fb224414ac8cb69f6a1b34277e3f79
workflow-type: tm+mt
source-wordcount: '1012'
ht-degree: 0%
---
# Verwenden eines Berichts

Verwenden Sie Berichte in [!DNL Adobe Commerce Intelligence], um geschäftliche Fragen zu beantworten - egal, ob Sie einfach den Umsatz dieses Monats im Vergleich zum Vorjahr sehen oder Ihre Anschaffungskosten für Ihre neueste [!DNL Google AdWords]-Kampagne verstehen möchten.

Wie sieht der Weg von der Frage zur Antwort genau aus?

Diese Route ist unten dargestellt, um Ihnen bei der Visualisierung dieses Prozesses zu helfen. Dieses Thema beleuchtet sowohl, wie Sie eine analytische Frage angehen, als auch die Backend-Logistik, die erforderlich ist, um Ihnen die benötigten Daten zu liefern.

## Beginnen wir mit der Frage

Sie wissen, dass Sie ständig Fragen stellen, um Ihr Geschäft zu verbessern, von der Erhöhung der Kundenzufriedenheit bis zur Senkung der Lieferkosten. Sie konzentrieren sich darauf, wie Sie Ihre Fragen in Analysen übersetzen können, die Ihnen bei der Entscheidungsfindung helfen.

Nehmen wir für dieses Beispiel an, dass Sie die folgende Frage beantworten möchten:

* Wie schnell konvertieren meine neuen Registrierenden?

## Kennzahlen identifizieren

Es ist an der Zeit, eine Liste möglicher Analysen und Messungen zu erstellen, um die Frage zu beantworten. Konzentrieren Sie sich in diesem Beispiel auf die folgende Metrik:

* Durchschnittliche Zeit von der Registrierung bis zum ersten Kaufdatum pro Verwendung.

Dadurch wird die durchschnittliche Zeit zwischen dem Registrierungsdatum und dem ersten Kaufdatum der Benutzenden angezeigt und eine Vorstellung davon gegeben, wie sich die Benutzenden in diesem letzten Schritt der Konversions-funnel verhalten.

## Ermitteln der Daten

Zu verstehen, was zu messen ist, verschafft uns nur einen Teil des Weges dorthin. Um die durchschnittliche Zeit von der Registrierung bis zum ersten Kaufdatum pro Benutzer zu bewerten, müssen Sie alle Datenpunkte identifizieren, aus denen Ihre Kennzahl besteht.

Schlüsseln Sie Ihre Kennzahl in ihre Kernkomponenten auf. Sie müssen die Anzahl der registrierten Personen, die Anzahl der Personen, die einen Kauf getätigt haben und die Zeit zwischen diesen beiden Ereignissen kennen.

Auf höherer Ebene müssen Sie wissen, wo Sie diese Daten in der Datenbank finden, insbesondere:

* Die Tabelle, die jedes Mal, wenn sich jemand registriert, eine Datenzeile aufzeichnet
* Die Tabelle, die jedes Mal, wenn jemand einen Kauf tätigt, eine Datenzeile aufzeichnet
* Die Spalte, die verwendet werden kann, um die Tabelle `purchase` mit der Tabelle `customer` zu verbinden oder darauf zu verweisen - dies ermöglicht es uns zu wissen, wer einen Kauf getätigt hat

Auf einer detaillierteren Ebene müssen Sie die genauen Datenfelder identifizieren, die für diese Analyse verwendet werden:

* Die Datentabelle und -spalte, die das Registrierungsdatum eines Kunden enthalten: z. B. `user.created\_at`
* Die Datentabelle und -spalte, die ein Kaufdatum enthalten: zum Beispiel `order.created\_at`

## Datenspalten für Analysen erstellen

Zusätzlich zu den oben beschriebenen nativen Datenspalten benötigen Sie auch einen Satz berechneter Datenfelder, um diese Analyse zu ermöglichen, einschließlich:

* `Customer's first purchase date`, die `MIN(order.created_at` eines bestimmten Benutzers zurückgibt)

Diese wird dann verwendet, um Folgendes zu erstellen:

* `Time between a customer's registration date and first purchase date`, die die Zeit zurückgibt, die zwischen der Registrierung und dem ersten Kaufdatum eines bestimmten Benutzers verstrichen ist. Dies ist die Grundlage für Ihre Metrik später.

Beide Felder müssen auf Benutzerebene erstellt werden (z. B. in der Tabelle `user`). Dies ermöglicht eine Normalisierung der Durchschnittsanalyse durch die Benutzer (d. h., der Nenner bei dieser Durchschnittsberechnung ist die Anzahl der Benutzer).

Hier kommen [!DNL Commerce Intelligence] ins Spiel! Sie können Ihre [!DNL Commerce Intelligence]-Data Warehouse verwenden, um die oben genannten Spalten zu erstellen. Wenden Sie sich an das Adobe-Analystenteam und nennen Sie uns die spezifische Definition Ihrer neuen Spalten für die Erstellung. Sie können auch den [Spalten-Editor](../../data-analyst/data-warehouse-mgr/creating-calculated-columns.md) verwenden.

Es empfiehlt sich, die Erstellung dieser berechneten Datenfelder in Ihrer Datenbank zu vermeiden, da dies eine unnötige Belastung für Ihre Produktions-Server darstellt.

## Metrik erstellen

Nachdem Sie nun über die erforderlichen Datenfelder für die Analyse verfügen, ist es an der Zeit, die entsprechende Metrik zu finden oder zu erstellen, um Ihre Analyse zu erstellen.

Führen Sie hier die folgende Berechnung durch:


_[SUMME von `Time between a customer's registration date and first purchase date`] / [Gesamtzahl der Kunden, die sich registriert und gekauft haben]_

Und Sie möchten sehen, dass diese Berechnung über die Zeit, oder den Trend, eingezeichnet wird basierend auf dem Registrierungsdatum eines Kunden. So erstellen Sie diese Metrik[&#128279;](../../data-user/reports/ess-manage-data-metrics.md) in [!DNL Commerce Intelligence]:

1. Wechseln Sie zu **[!UICONTROL Data]** und wählen Sie die Registerkarte `Metrics` aus.
1. Klicken Sie auf **[!UICONTROL Add New Metric]** und wählen Sie die Tabelle `user` aus (in der Sie die Dimensionen oben erstellt haben).
1. Wählen Sie aus dem Dropdown-Menü `Average` in der Spalte `Time between a customer's registration date and first purchase date` in der Tabelle `user` nach der Spalte `Customer's registration date` geordnet aus.
1. Fügen Sie alle relevanten Filter oder Filtersätze hinzu.

Diese Metrik ist jetzt bereit.

## Erstellen des Berichts

Wenn die neue Metrik eingerichtet ist, können Sie sie verwenden, um die durchschnittliche Zeit zwischen der Registrierung und dem ersten Kaufdatum nach Registrierungsdatum zu melden.

Wechseln Sie einfach zu einem beliebigen Dashboard und [erstellen Sie einen Bericht](../../data-user/reports/ess-manage-data-metrics.md) anhand der oben erstellten Metrik.

### `Visual Report Builder` {#visualrb}

[Die `Visual Report Builder`](../../data-user/reports/ess-rpt-build-visual.md) ist die einfachste Möglichkeit, Ihre Daten zu visualisieren. Wenn Sie mit SQL nicht vertraut sind oder schnell einen Bericht erstellen möchten, ist die Visual Report Builder die beste Lösung. Mit nur wenigen Klicks können Sie Metriken hinzufügen, Ihre Daten segmentieren und Berichte erstellen, um sie in Ihrem gesamten Unternehmen zu verwalten. Diese Option ist sowohl für Anfänger als auch für Experten ideal, da sie keine technische Expertise erfordert.

|  |  |
|--- |--- |
| **Perfekt für…** | **Das ist nicht so toll für…** |
| - Alle Ebenen der Analyse/des technischen Erlebnisses<br>- Schnelles Erstellen von Berichten<br>- Erstellen von Analysen zur Weitergabe an andere Benutzer | - Analysen, die SQL-spezifische Funktionen erfordern<br>- Testen neuer Spalten - Berechnete Spalten hängen von Aktualisierungszyklen für die anfängliche Datenpopulation ab, während solche, die mit SQL erstellt wurden, dies nicht tun. |

{style="table-layout:auto"}

### Berichtsbeschreibungen und Bilder

#### Hinzufügen von Beschreibungen zu Berichten

Beim Erstellen von Berichten, die für andere Mitglieder Ihres Teams freigegeben werden, empfiehlt Adobe, Beschreibungen hinzuzufügen, die es anderen Benutzern ermöglichen, Ihre Analyse besser zu verstehen.

1. Klicken Sie oben in einem Bericht auf **[!UICONTROL i]**.
1. Geben Sie eine Beschreibung in das Wortfeld ein.
1. Klicken Sie auf **[!UICONTROL Save Description]**.

Siehe unten:

![Diagrammbeschreibung](../../assets/Chart_Description.gif)

#### Exportieren von Berichten als Bilder

Müssen Sie einen Bericht in eine Präsentation oder ein Dokument aufnehmen? Jeder Bericht kann über das Menü `Report Options` oben rechts in jedem Bericht als Bild (im PNG-, PDF- oder SVG-Format) gespeichert werden.

1. Klicken Sie auf das Zahnradsymbol in der oberen rechten Ecke eines Berichts.
1. Wählen Sie aus dem Dropdown-Menü `Enlarge` aus.
1. Wenn der Bericht größer wird, klicken Sie oben rechts im Bericht auf **[!UICONTROL Download]**.
1. Select verwendet das bevorzugte Bildformat aus der Dropdown-Liste. Der Download beginnt sofort.

Siehe unten:

![Animierte Demonstration zum Exportieren eines Berichts als Bilddatei](../../assets/exp-rep-as-image.gif)
