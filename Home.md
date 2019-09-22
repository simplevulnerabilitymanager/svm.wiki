
# Preguntas y respuestas frecuentes (FAQ)

## Que es Simple Vulnerability Manager?

Es un programa que gestiona los proyectos de análisis de vulnerabilidades y genera reportes en Microsoft Word. Además agiliza la ejecución de scanners de vulnerabilidades con un simple click.



## Cómo creo un proyecto nuevo?

Para poder trabajar en SVM debes crear un proyecto asignándole un nombre, para realizar esto puedes hacerlo yendo al menú "**Proyectos**" luego a "**Nuevo**" y escribes un nombre de proyecto en el campo "**Proyecto**". También puedes crear un proyecto nuevo utilizando la combinación de teclas "**CTRL + N**"


## Cual es la contraseña?

La contraseña por defecto es: **Ulises2k**

## Me dice que Microsoft Excel no se encuentra, como lo soluciono?

Esto se debe a un problema en la instalación de **Microsoft Office 365** en la cual falta una entradas en el registro de Windows. Para solucionar esto debes crear un archivo de texto con extension .reg con el siguiente contenido y luego abrirlo para que se importe al registro de Windows.

Para Windows 32 bits, crear el archivo "**fix_excel_32bits.reg**" con el siguiente contenido


---------------fix_excel_32bits.reg-----------------------

`Windows Registry Editor Version 5.00`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}]`
`@="Microsoft Excel Application"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\Implemented Categories]`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\Implemented Categories\{000C0118-0000-0000-C000-000000000046}]`
`@=""`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\InprocHandler32]`
`@="ole32.dll"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\InprocServer32]`
`"Assembly"="Microsoft.Office.Interop.Excel, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71E9BCE111E9429C"`
`"Class"="Microsoft.Office.Interop.Excel.ApplicationClass"`
`"RuntimeVersion"="v2.0.50727"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\InprocServer32\15.0.0.0]`
`"Class"="Microsoft.Office.Interop.Excel.ApplicationClass"`
`"Assembly"="Microsoft.Office.Interop.Excel, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71E9BCE111E9429C"`
`"RuntimeVersion"="v2.0.50727"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\LocalServer32]`
`@="C:\\Program Files\\Microsoft Office\\Root\\Office16\\EXCEL.EXE /automation"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\ProgID]`
`@="Excel.Application.16"`

`[HKEY_CLASSES_ROOT\CLSID\{00024500-0000-0000-C000-000000000046}\VersionIndependentProgID]`
`@="Excel.Application"`


---------------fix_excel_32bits.reg-----------------------

Si tenes Windows 64 bits crea el siguiente archivo:

---------------fix_excel_64bits.reg-----------------------

`Windows Registry Editor Version 5.00`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}]`
`@="Microsoft Excel Application"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\Implemented Categories]`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\Implemented Categories\{000C0118-0000-0000-C000-000000000046}]`
`@=""`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\InprocHandler32]`
`@="ole32.dll"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\InprocServer32]`
`"Assembly"="Microsoft.Office.Interop.Excel, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71E9BCE111E9429C"`
`"Class"="Microsoft.Office.Interop.Excel.ApplicationClass"`
`"RuntimeVersion"="v2.0.50727"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\InprocServer32\15.0.0.0]`
`"Class"="Microsoft.Office.Interop.Excel.ApplicationClass"`
`"Assembly"="Microsoft.Office.Interop.Excel, Version=15.0.0.0, Culture=neutral, PublicKeyToken=71E9BCE111E9429C"`
`"RuntimeVersion"="v2.0.50727"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\LocalServer32]`
`@="C:\\Program Files (x86)\\Microsoft Office\\Root\\Office16\\EXCEL.EXE /automation"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\ProgID]`
`@="Excel.Application.16"`

`[HKEY_CLASSES_ROOT\WOW6432Node\CLSID\{00024500-0000-0000-C000-000000000046}\VersionIndependentProgID]`
`@="Excel.Application"`

---------------fix_excel_64bits.reg-----------------------

