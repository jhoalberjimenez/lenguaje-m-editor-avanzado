# lenguaje-m-editor-avanzado
# Script de limpieza en lenguaje M — `ventas_raw`

Script utilizado en el Editor avanzado de Power Query (Power BI Desktop) para limpiar los espacios de `nombre_producto`, normalizar `categoria`, eliminar registros de prueba y aplicar los tipos de datos finales.

```powerquery
let
    // Paso 1: Fuente de datos original cargada desde Especificar datos
    Origen = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("XZDRSsMwFIZfJfR6lSRttF6ubqDoYLiKF2WMLI0aaJOSJuLr7Bl8hL6YJ9HB4t3JFz7+/5y2zVR3+JTa8WyRaTMcrTyM1nReOANEcCffjVXhd7RSqADfpPjgf9J+0WYEGHriozMj2lqDCENA7swweseFmr81PAnF+ApjmCimZY5Jjlm0KaCN8ZNED5r38wkqKBFiuBBygmwzBan6J1dRLkJ0I0XPO4M2Uswn/Stvn1/W9RKGW5aKhEaxjKlaOWNR+Rj6irRvyZK6NMdFFFlIXHro6Htu5YTqBsjSd/E0sGVqERyta0C73Qqtv5y0Gk7U1OiyJSkSrzgf5wbQqzwKPqD7Vci5vEnFUiestv8B", BinaryEncoding.Base64), Compression.Deflate)), let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [Columna1 = _t, Columna2 = _t, Columna3 = _t, Columna4 = _t, Columna5 = _t]),

    // Paso previo generado por Power BI: tipado inicial de columnas genéricas
    #"Tipo cambiado" = Table.TransformColumnTypes(Origen,{{"Columna1", type text}, {"Columna2", type text}, {"Columna3", type text}, {"Columna4", type text}, {"Columna5", type text}}),

    // Paso previo generado por Power BI: promover la primera fila como encabezado
    #"Encabezados promovidos" = Table.PromoteHeaders(#"Tipo cambiado", [PromoteAllScalars=true]),

    // Paso 2: Eliminar espacios al inicio y al final de nombre_producto
    // Evita duplicados aparentes o fallos de coincidencia por espacios heredados
    LimpiarEspacios = Table.TransformColumns(
        #"Encabezados promovidos",
        {{"nombre_producto", each if _ = null then null else Text.Trim(_), type text}}
    ),

    // Paso 3: Estandarizar categoria a Title Case
    // Unifica variantes como "computación", "COMPUTACIÓN" y "Computación" antes de filtrar
    EstandarizarCategoria = Table.TransformColumns(
        LimpiarEspacios,
        {{"categoria", each if _ = null then null else Text.Proper(_), type text}}
    ),

    // Paso 4: Filtrar registros de prueba después de estandarizar
    // Excluye "Prueba" (ya normalizada por Text.Proper) para dejar solo ventas reales
    EliminarPruebas = Table.SelectRows(
        EstandarizarCategoria,
        each [categoria] <> "Prueba"
    ),

    // Paso 5: Definir tipos de datos definitivos para el modelo analítico
    // id_venta: entero | nombre_producto y categoria: texto | precio: número | fecha_venta: fecha
    TiparColumnas = Table.TransformColumnTypes(
        EliminarPruebas,
        {
            {"id_venta", Int64.Type},
            {"nombre_producto", type text},
            {"categoria", type text},
            {"precio", type number},
            {"fecha_venta", type date}
        }
    )
in
    TiparColumnas
