# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [1.0.10] - 2026-12-04

### Corretto
- Il salvataggio della configurazione non va più in errore dove la cartella principale di Magento non è scrivibile
  (Adobe Commerce Cloud, server con permessi ristretti): il file della manutenzione ora è `var/3com.maintenance`.
  Il vecchio file `3com.maintenance` nella cartella principale viene ancora riconosciuto e rimosso alla disattivazione.

### Sicurezza
- Con la manutenzione attiva l'header `X-Requested-With: XMLHttpRequest` non permette più di aggirare il blocco:
  le chiamate AJAX dei visitatori non abilitati ricevono un 503 JSON, tranne `customer/section/load` (dati privati
  usati dalla pagina di cortesia).
- API REST, SOAP e GraphQL rispondono 503 durante la manutenzione (prima restavano aperte). Admin e IP abilitati
  continuano a funzionare come prima; gli spazi nella lista IP ora vengono ignorati.

## [1.0.9] - 2026-11-18

### Modificato
- Supporto a PHP 8.5 (Magento 2.4.9).

## [1.0.8] - 2026-11-17

### Corretto
- PHP 8.1 di nuovo supportato (la versione precedente richiedeva per errore PHP 8.2), per Magento 2.4.4 – 2.4.6.

## [1.0.7] - 2026-11-17

### Modificato
- File LICENSE nella radice del pacchetto.
- `module.xml` dichiara l'ordine di caricamento dopo i moduli Magento che il modulo usa.
- `composer.json`: requisiti espliciti per PHP e per i moduli Magento usati.

## 1.0.6

- Fix: la lista IP vuota ma già presente nel database non causa più un errore di chiave duplicata in `3com:maintenance:enable`.
- Fix: la pulizia della cache dopo enable/disable usa il Cache Manager di Magento invece di lanciare `php bin/magento` con `exec()`.
- Fix: il redirect alla pagina di cortesia restituisce la risposta dal plugin invece di chiamare `exit` (conformità standard Magento2).

## 1.0.5

- Fix: aggiunto `etc/acl.xml` (la risorsa della sezione di configurazione non era dichiarata, quindi non assegnabile ai ruoli); corretta la descrizione del comando `Disable`.

## [1.0.4] - 2026-07-08

### Fixed
- Compatibilità PHP 8.4: parametro `$name` del costruttore reso nullable esplicito (`?string`) e tipo di ritorno `int` sul metodo `execute()` dei comandi console `Enable` e `Disable`. Assorbe le patch composer PHP 8.4 che il progetto store applicava su questo modulo.

## [1.0.3] - 2026-06-19

### Fixed
- `events.xml`: corretto il nome dell'evento, ora allineato all'id della sezione (`admin_system_config_changed_section_threecommerce_maintenance`), così l'observer `ConfigSaveObserver` viene effettivamente eseguito al salvataggio della configurazione.
- `system.xml`: corretto `showInDefault` del campo `ipList` da `6` (valore non valido) a `1`.

## [1.0.2] - 2026-06-01

## [1.0.1] - 2025-05-08

## [1.0.0] - 2025-04-29

- Prima release del modulo Magento 2 per la modalità di manutenzione.