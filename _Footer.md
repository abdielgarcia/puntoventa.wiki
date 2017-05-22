



DECLARE @INS_DESCRIPCION AS nvarchar(400),
		@INS_FECHA_VENCIMIENTO SMALLDATETIME,
		@ASUNTO_CORREO VARCHAR(100),
		--@CORREO VARCHAR(200) = 'gdiaz@xpersoft.net;asojo@xpersoft.net;soporte@xpersoft.net;ocampos@xpersoft.net;psandi@xpersoft.net;agarcia@xpersoft.net;cmadriz@xpersoft.net',
		@CORREO VARCHAR(200) = 'agarcia@xpersoft.net',
		@CUERPO VARCHAR(500),
		@CANTIDAD_USUARIOS NUMERIC(6)

DECLARE CRS_CLIENTES CURSOR FOR    SELECT INS_DESCRIPCION,COS_FECHA_PAGO,COS_CANTIDAD_USUARIO
			FROM PAR_INSTITUCION INS (NOLOCK)
			INNER JOIN PAR_CONTRATO_SLA SLA (NOLOCK)
			ON INS.INS_CODIGO = SLA.INS_CODIGO
					WHERE Cast( DATEADD(MONTH,-1,COS_FECHA_PAGO) as date) = Cast( GETDATE()as date)
					OR  Cast( DATEADD(DAY,-7,COS_FECHA_PAGO) as date) = Cast( GETDATE()as date)

OPEN CRS_CLIENTES

FETCH NEXT FROM CRS_CLIENTES INTO @INS_DESCRIPCION,@INS_FECHA_VENCIMIENTO,@CANTIDAD_USUARIOS
WHILE @@fetch_status = 0
BEGIN
    PRINT @INS_DESCRIPCION
	
		SELECT @CUERPO = CONCAT ('NOTIFICACIÓN DE VENCIMIENTO DE PAGO DE CONTRATO<br><br> Cliente: ',  @INS_DESCRIPCION, '<br><br>',
		'Fecha vencimiento: ', CONVERT(VARCHAR, @INS_FECHA_VENCIMIENTO,103) , '<br><br>',
		'Cantidad licencias: ', @CANTIDAD_USUARIOS , '<br><br>',
		'Recordatorio automáticamente al encontrar que la fecha de vencimiento del pago está próxima a vencer. ',  CONVERT(VARCHAR, @INS_FECHA_VENCIMIENTO,103),
		'<br><br> <b><p style="text-align: center;"><font size=2>Este es un comunicado automático. ©2017 XperSoft.</font></p></b>')

	SET @ASUNTO_CORREO='Notificación Automática- vencimiento de Pago Contrato';

	EXEC msdb.dbo.sp_send_dbmail @profile_name = 'Perfil de Envio de correo', 
		@recipients = @CORREO, 
		@subject = @ASUNTO_CORREO, 
		@body = @CUERPO, 
		@body_format = 'HTML'; 

    FETCH NEXT FROM CRS_CLIENTES INTO @INS_DESCRIPCION,@INS_FECHA_VENCIMIENTO,@CANTIDAD_USUARIOS

END

CLOSE CRS_CLIENTES
DEALLOCATE CRS_CLIENTES

