## Installation


![inst1](https://user-images.githubusercontent.com/93765174/212183286-e1a220c8-c6fc-4a83-9b4f-fa435f980717.png)


![inst2](https://user-images.githubusercontent.com/93765174/212182402-bac5fc33-26d5-4ad5-99fd-5080f3174855.png)


![inst3](https://user-images.githubusercontent.com/93765174/212182404-a7511ff8-f28e-4aed-a543-ae87fdd85f56.png)


![inst4](https://user-images.githubusercontent.com/93765174/212182410-ec1c44a5-9654-4dff-a2cb-0fe95af4cce1.png)


## Third party type mask set up


![tpt](https://user-images.githubusercontent.com/93765174/212170142-a0676d1b-5bff-4e5c-b93d-bc8515a9efa4.png)

> :information_source:  If your language uses non latin characters

  1. Make sure (TE_) in the Third Party Types dictionary is in Latin.

  2. Up to Dolibarr version 16 the 3rd party Types dictionary **does not** support
non latin characters after (TE_), but you can achieve this with a small change in
htdocs/core/lib/functions2.lib.php (**This is fixed in 17.0.0**)

from

`$masktype_value = substr(preg_replace('/^TE_/', '', $objsoc->typent_code), 0, dol_strlen($regType[1]));`

to

`$masktype_value = dol_substr(preg_replace('/^TE_/', '', $objsoc->typent_code), 0, dol_strlen($regType[1]));`

![TPT1](https://user-images.githubusercontent.com/93765174/212170150-d9b3025c-63df-48b2-aa28-2665276b1576.png)


![TPT2](https://user-images.githubusercontent.com/93765174/212170153-e3a07b65-2713-411c-b07e-6fff9ddd7f27.png)


# Mercure setup


![MER1](https://user-images.githubusercontent.com/93765174/212172753-4b84d95d-778d-44bf-862f-005a2373daee.png)


![MER2](https://user-images.githubusercontent.com/93765174/212172844-3100ee3c-b619-4b58-922a-1e7863500d20.png)


> :warning: Make sure the number of t's in the mercure mask is the same as the number of characters after TE_ in the 3rd party Types dictionary.

e.g {ttt}{0000} -> TE_ABC , {t}{0000} -> TE_C

![MER3](https://user-images.githubusercontent.com/93765174/212170155-8f06130a-1873-4d55-9e64-fdc734a43af1.png)


