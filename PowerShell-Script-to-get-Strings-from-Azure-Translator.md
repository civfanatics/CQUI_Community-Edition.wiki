This is a basic PowerShell script that will use the Microsoft Azure Translator service to get localized versions of strings.  This script is rough and requires manually copying the output on screen to somewhere useful (like notepad), however, it gets the job done.
(TODO: Make the script look nice and produce an output file, etc.)

## Setting Up
Successfully executing the script requires setting up a "Cognitive Services" resource in Azure.  This can be done for free with a free Azure account.
Follow the directions here: https://docs.microsoft.com/en-us/azure/cognitive-services/translator/translator-how-to-signup

This should not take very long to do.  Placing all of your resources associated with the Cognitive Services in a single region does make things easier.

## The Script (with example usage)
The PowerShell script takes in the LOC identifier Tag and the text to be translated.  Multiple items can be specified; the output will group items together by language, sorted by tag (see output example below).

**Note:** The script requires that the API Key from Cognitive Services resource in Azure be filled in, as well as the region value.  The values can be found on the Azure portal in your subscription:

![image](https://user-images.githubusercontent.com/8787640/92697180-cbeb5000-f2ff-11ea-90da-d356ec8b4fda.png)

This example has 4 strings to translate from English to one of 10 Civ6 languages supported by CQUI:
```powershell
$valsToTranslate = @(
    @{Tag = "LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER"; ValString = "Suzerain in CityState Banner" },
    @{Tag = "LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER_TOOLTIP"; ValString = "Show the Civilization Icon of the Suzerain of a City State in the City State Banner" },
    @{Tag = "LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER"; ValString = "War Icon in CityState Banner" },
    @{Tag = "LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER_TOOLTIP"; ValString = "When at war with a City State, show the War Icon in the city banner of that city state" } 
)

function Get-Translations
{
    param ($translateToUriPart, $stringToTranslate)
    $apiKey = 'YOUR_API_KEY'
    $header = @{'Ocp-Apim-Subscription-Key' = $apiKey; 'Ocp-Apim-Subscription-Region' = 'YOUR_SUBSCRIPTON_REGION' }
    $textToTranslate = '[ {"Text":"' + $stringToTranslate + '"} ]'

    $requestURL = 'https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&from=en' + $translateToUriPart
    $resp = Invoke-RestMethod -Uri $requestURL -Headers $header -Method Post -ContentType 'application/json; charset=UTF-8' -Body $textToTranslate
    $resp
}

$civ6Langs = @( [PSCustomObject]@{Translator='de'; Civ6='de_DE'},
                [PSCustomObject]@{Translator='es'; Civ6='es_ES'},
                [PSCustomObject]@{Translator='fr'; Civ6='fr_FR'}, 
                [PSCustomObject]@{Translator='it'; Civ6='it_IT'}, 
                [PSCustomObject]@{Translator='ja'; Civ6='ja_JP'}, 
                [PSCustomObject]@{Translator='ko'; Civ6='ko_KR'}, 
                [PSCustomObject]@{Translator='pl'; Civ6='pl_PL'}, 
                [PSCustomObject]@{Translator='pt'; Civ6='pt_BR'}, 
                [PSCustomObject]@{Translator='ru'; Civ6='ru_RU'}, 
                [PSCustomObject]@{Translator='zh-Hans'; Civ6='zh_Hans'})
$translateToPart = ''
foreach ($lang in $civ6Langs)
{
    $translateToPart += "&to=" + $lang.Translator
}

$translatedVals = [System.Collections.ArrayList]@()

foreach ($val in $valsToTranslate)
{
    $resp = Get-Translations -translateToUriPart $translateToPart -stringToTranslate $val.ValString
    $translationsArray = [System.Collections.ArrayList]@()
    foreach ($translation in $resp.translations)
    {
        $civ6langStr = ($civ6Langs | Where-Object {$_.Translator -eq $($translation.to)}).Civ6
        $translatedVals.Add(@{tag = $val.Tag; text = $translation.text; lang = $civ6langStr; xmlouttext = ""}) | Out-Null
    }
}

foreach ($translated in $translatedVals)
{
    $xmlText = "<Replace Tag=""$($translated.tag)"" Language=""$($translated.lang)"">`n"
    $xmlText += "    <Text>$($translated.text)</Text>`n"
    $xmlText += "</Replace>`n"
    $translated.xmlouttext = $xmlText
}

$sortedTranslatedVals = $translatedVals | Sort-Object -Property {$_.lang;$_.tag} 
$outText = ''
$curLang = $sortedTranslatedVals[0].lang
foreach ($stv in $sortedTranslatedVals)
{
    if ($stv.lang -ne $curLang)
    {
        $curLang = $stv.lang
        $outText += "`n"
    }

    $outText += $stv.xmlouttext
}

$outText
```

## Output (partial)
The script will output the XML to be pasted into the various XML Language files for Civ6.  This example output below is from the above script, showing the translations for the first 2 (of 10 total) languages, German (de_DE) and Spanish (es_ES).

```xml
<Replace Tag="LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER" Language="de_DE">
    <Text>Suzerain in CityState Banner</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER_TOOLTIP" Language="de_DE">
    <Text>Zeige die Zivilisationsikone des Suzerains eines Stadtstaates im Stadtstaat Banner</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER" Language="de_DE">
    <Text>Kriegssymbol in CityState Banner</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER_TOOLTIP" Language="de_DE">
    <Text>Wenn Sie sich im Krieg mit einem Stadtstaat befinden, zeigen Sie die Kriegsikone im Stadtbanner dieses Stadtstaates</Text>
</Replace>

<Replace Tag="LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER" Language="es_ES">
    <Text>Suzerain en CityState Banner</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_SUZERAIN_IN_CITYSTATE_BANNER_TOOLTIP" Language="es_ES">
    <Text>Mostrar el icono de la civilización del Suzerain de un estado de la ciudad en el estandarte del estado de la ciudad</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER" Language="es_ES">
    <Text>Icono de guerra en CityState Banner</Text>
</Replace>
<Replace Tag="LOC_CQUI_SHOW_WAR_ICON_IN_CITYSTATE_BANNER_TOOLTIP" Language="es_ES">
    <Text>Cuando esté en guerra con un estado de la ciudad, muestre el icono de guerra en la bandera de la ciudad de ese estado de la ciudad</Text>
</Replace>
```