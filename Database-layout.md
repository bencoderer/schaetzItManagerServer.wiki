Schaetzer {
    Id,
    IdInOperatorDb,
    OperatorKey,
    NameUndAdresse,
    Indate,
    SentToServerDate,
}

Schaetzung{
   Schaetzer,

   Schaetzwert,
   Indate
}

SchaetzerSyncedToOperator {
   Schaetzer,

   OperatorKey,
   SentToOperatorDate,
}