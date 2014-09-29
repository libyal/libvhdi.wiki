# Python development

## Get version
```
import pyvhdi

pyvhdi.get_version()
```

## Open file
```
import pyvhdi

vhdi_file = pyvhdi.file()

vhdi_file.open("image.vhd")

vhdi_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyvhdi

file_object = open("image.vhd", "rb")

vhdi_file = pyvhdi.file()

vhdi_file.open_file_object(file_object)

vhdi_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyvhdi

help(pyvhdi)
help(pyvhdi.file)
```

