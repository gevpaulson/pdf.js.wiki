`function OnBeforeEventAddHandler(&$event, &$lid, &$arFields, &$message_id, &$files)
	{
		if ($event == "FORM_FILLING_REFER_TO_THE_CHIEF_DOCTOR" || $event == "FORM_FILLING_ASK_QUESTION")
		{
			Loader::includeModule("form");
			$RESULT_ID = $arFields["RS_RESULT_ID"];
			$arAnswer = CFormResult::GetDataByID($RESULT_ID, ["FILES"], $arResult, $arAnswer2);
			if (isset($arAnswer["FILES"]) && ($message_id == 30 || $message_id == 31))
			{
				$file_id = (int)$arAnswer["FILES"][0]["USER_FILE_ID"];
				$files = [$file_id];
			}
		}
	}`