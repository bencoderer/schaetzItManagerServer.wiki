	Schaetzer {
		IdInOperatorDb,
		OperatorKey,
		NameUndAdresse,
		Indate,
		relations: Schaetzung ,
		relations: SchaetzerSyncedToOperator 
	}

	Schaetzung{
	   Schaetzwert,
	   Sortorder,
	   Indate
	}

	SchaetzerSyncedToOperator {
	   OperatorKey,
	   SentToOperatorDate,
	}