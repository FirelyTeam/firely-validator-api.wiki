ValidationContext.cs
	• ResolveExternalReferences/OnExternalResolutionNeeded - we moeten documenteren wanneer dit precies aangeroepen wordt, dit gaf wat verwarring bij het Simplifier team
	• Ik denk dat we twee dingen nodig hebben (in de versie 1.0 had ik deze switch ook gemaakt,maar niet altijd de juiste conclusie getrokken): volgens mij hebben we een settings object nodig + een gedeeld stuk state tussen de validatie-objectjes (bijvoorbeeld om per validatie-invocatie (wat dat dan ook is) state te hebben (bijv om cycles te kunnen detecteren). Verschil tussen Context en Settings?  Misschien…voor settings is er een default, maar wij hebben toch echt een terminologyservice etc nodig. En een IResourceResolver etc.
	• Waarschijnlijk zitten hier compile-time en run-time settings door elkaar?
	• ToTypedElement is hier natuurlijk getruukt omdat dat versie-specifieke code aanroept.  Wanneer is deze functie nodig?  Ik merk dat voor 1.0 goldt dat voor het simplifier team onduidelijk was wanneer dit nou gebeurde en via welke callback.  Misschien moet de validator minder slim worden hier, en simpelweg een enkel event/func in de settings hebben (nu is het een twee-lagige aanpak, eerst het event proberen en als dat niet lukt nogmaals de resource resolver - dit is natuurlijk niet duidelijk voor de gebruiker van de validator z0e ExternalReferenceResolutionNeeded())
	• Gek dat er een read-only property in deze settings-achtige klasse zit? (Filter)
	• We moeten er voor zorgen dat je geen ValidationContext kunt maken als die niet aan de minimumeisen voldoet (e.g. een terminology service moet er gewoon zijn).
	• De snapshot generator lijkt er te zijn uitgewerkt, toch?  Dat wordt nu altijd extern gedaan?

	
IValidatable.cs
	• De extension methods hoeven geen Asynx suffix meer te hebben - async is tegenwoordig de default ;-)
	• And the #1 question - should we still do this against ITypedElement?  We should in any case avoid using .Location, and .Definition, since those are going to disappear.  It's attractive to move over to ITypedDictionary (or whatever) so we can easily create test instances from simple dynamics or objects.

AssertionExtensions.cs
	• Ik zou het liever hebben dat elke component die een IssueAssertion toevoegt, ook de conclusie trekt en dus een ResultAssertion toevoegt.  Of we maken IssueAssertion een kind ("detail") van een ResultAssertion.  Of een subklasse van ResultAssertion.  
	• Kunnen er geen Issues zijn die enkel waarschuwingen zijn?  Nu wordt het altijd omgezet in een FAILURE toch?
	• GetIssueAssertions lijkt te suggeren dat IssueAssertion al een kind van ResultAssertion is. Nice.  Maar wat gebeurt hier dan? Is dit om de algemene problematiek op te lossen dat als er diep beneden een issue ontstaat dat je die helemaal omhoog probeert te werken?  (goed voor de performance, ipv de hele boom doorakkeren naar een Result.FAILURE?)
	• Ik denk dat we iets moeten verzinnen dat een implementator (buiten ons twee) van nieuwe validatieblokjes "vanzelf" goed doet.  Hoe moet bijv. Martijn weten dat hij deze extensiemethodes moet gebruiken?  Ik had ook de neiging ze internal te maken, omdat ze zo specifiek zijn - maar blokjesauteurs moeten dit nu ook kunnen. Dit is nog een puzzel denk ik.

Children.cs
	• Hoort aande "Impl" kant van het verhaal, is toch een concrete implementatie?
	•   result += await matchResult.Matches.Select(m => m.Assertion.Validate(m.InstanceElements, vc)).AggregateAsync();   Dit is een magische regel, hier recursed de validator en wordt de boom doorlopen. Hier dringen zich ook vragen op als: hoe komt een ResultAssertion omhoog (dit zit ook nog in ElementSchema trouwens - en alles met sub-groepen). Maar nog belangrijker (en iets zegt me dat dat niet juist is), het Child blokje bepaalt het "schedulen" van nieuwe validatietaken.  Wat als we een breadth-first wilde doen?  Wat als we de blokjes echt parrallel willen valideren?  Dan wordt dat opeens een de verantwoordelijkheid/configuratie van het Child blokje.  Dat klinkt raar!  Wellicht zou de Children.cs in zijn validatiecontext op zoek moeten naar een "Scheduler" object waaraan hij de child-validatie stapjes aanbiedt.

ElementSchema.cs
	•  // TODO: should we do this, so we have always an Id?   We should not generate an Id.  Either we decide that we don't do anonymous groups (all generators should supply a name here, they know better than us what a good name would be), or we recognize the need for anonymous groups (much like  {   } scopes within a function in C#), and they just don’t have an id.
	•  //TODO: can we do this as well? Makes it a bit shorter..  No, that would make every assertion IGroupValidatable, no?

ElementDefinitionAssertionFactory
	• This was a test so we could let Abel implement another implementation I think.  Now, it is true that we want third parties to insert/add their own rules or change the way existing rules are created from a StructureDefinition. But I doubt this is the way to do it.  It forces you to implement a large interface (even if all you want to do is influence the generation of, say, a specific sub-group of BindingAssertions). 
	• (waarom nou weer engels???)

IElementSchema.cs
	• Deze interface heeft maar 1 implementatie - waar hebben we deze eigenlijk voor?  Waarschijnlijk is het meest nuttige aspect dat het een "container" is voor andere regels - maar zullen we het dan niet een andere naam geven?

IncorrectElementDefinitionException.cs
	• Is this an exception thrown when we find  a "compiletime" mistake?  
	• Yes, how to handle compile exceptions.  Here: just throw a CompileException (or this one).  In the shim we make around this new code in the old validator, we should catch it and turn it into a classic OperationOutcome.
	
ISchemaResolver.cs
	• Als we zorgen dat onze compiler deze ook implementeert, en laten ISchemaResolver implementeren bovenopde Car, dan kunnen we die combineren tot iets wat EN betaande schemas resolved EN JIT-compilet als je iets onbekends tegenkomt tijdens validatie (Extension.url, Meta.profile).
	
ITerminologyServiceNEW.cs
	• In lijn brengen met ICodeValidationService (uit het Car project), zoals we al hadden gezien.

ReferenceAssertion
	• Should move to Impl.
	• It seems the constructor is taking a Func<string,Task<IElementSchema>>…..Isn't that ISchemaProvider?  Are these the same?  But isn't ISchemaProvider a static part of the IValidationContext?  Needs this be more dynamic?
	• I think this is merging compile time and runtime…… while the compilation of the referred schema should be done at compile time, we're actually kind of "delaying" by awaiting the task at runtime. Why otherwise is this a Task<> and not an IElementSchema?
	• This raises a fundamental question: if one schema references another, shouldn't the other schema get compiled too?  Is this necessarily different from when a profile "references" a datatype in one of its elements?  Is there a difference in strategy between typeRef's code and profile/targetProfile?  Should generation of these schema's be delayed?
	• The validation of a reference has always been special, you are actually starting a new validation on a new instance,  - how much does the new validator instance need to know about the current validation of the instance?  Sure, it uses the same ValidationContext, but would it also be able to share other data (the state that I mentioned before? Or is this when a new clean slate state would be instantiated?)
	• Waarom gebruiken we hier PROCESSING_CATASTROPHIC_FAILURE?  Dat lijkt me voor stoppende hardisks, branded RAM geheugen en nog erger.
	• Waar kwam op regel 83 die todo vandaan - moet hier nog iets?
	• Regel 125 - dit lijkt nog niet af. 
	• Dit is de moeilijkste van allemaal. TODO voor mezelf: nogmaals reviewen als we hem samen langs zijn geweest.

ValidationResult
	• We gebruiken UNDECIDED nog veel te weinig.  Dat klopt wel, want de oude validator had die uitkomst niet (alhoewel dat wel had gemoeten).  Eigenlijk nog een keer alle successes/failures langs om te kijken welke UNDECIDED moeten worden.  Dat levert natuurlijk uitdagingen op om de nieuwe validator te gebruiken voor de oude situatie, want welke UNDECIDED werd uiteindelijk een TRUE en welke een FALSE in de oude validator?
	• Evidence1? Die heeft documentatie nodig ;-)

Trace.cs
	• Moet hier nog iets met de TODO's bovenin?

Support folder
	• Dat zijn natuurlijk allemaal hoofdpijndossiers die we even door moeten lopen….

TypeCaseBuilder
	• Dit ziet er uit als een stukje compiler dat niet in deze runtime thuishoort…
	• Moet deze klasse publiek zijn?
	• Waarom behandelen we Extensions in typeRefs anders dan andere datatypes? Er is natuurlijk wel iets aan de hand met die "url", die feitelijk naar een late-bound schema verwijst. Is dat het?
	• Waar handelen we Meta.profile af (niet hier hoor, maar denk er nu aan)
	• Ik was even in de war vanwege de naam van deze klasse omdat ik dacht dat dit de cases zou opbouwen voor een slice-by-type (zit er natuurlijk wel erg dicht bij). Idd, je bouwt dezelfde soort type case op als voor slicing? Dan is het toch een goede naam.
	• BuildSliceAssertionForTypeCases -> is "code" soms null. Je hebt vast gelijkt, wanneer gebeurde dat ook alweer?
	• TODO: Location staat er nog ergens in een string.
	• Profile/targetprofile/extension generation is not completely correct.

ValidationExtensions.cs
	• Waarom doen we in de 3e overload "Single"?  We hebben ook ergens code om als je een IValidatable tegen een collectie van inputs aanhoudt om dan de IValidatable tegen elk van de instances in de input aanhoudt - is dat hier ook niet wat je wil?  (kan het nu niet zien, omdat hij maar 1 keer gereferenced wordt, door de overload vlak boven hem).
	• "// to protect that IValidatables are executed with null"  had het dan niet `input?.Any() == true` moeten zijn?
	• "Uri? uri"  -> hoe kunnen deze functies werken met een null in uri?  getSchema kan daar vast niet tegen?  Waarom mag uri null zijn als er een enkele input is, maar niet (laatste overload) als er een collectie van inputs is?

ValueElementNode
	• Deze klasse moet vast `internal` zijn.
	• Misschien kunnen we AddValueNode/ValueElementNodeExtensions gewoon een lokale functie maken van de betreffende Validate() function - we herbruiken deze denk ik nergens?
	• We wrappen nu volgens mij ELKE node van een instance in deze node, en hij simuleert een .Value indien nodig. Dit genereert dus 2x zoveel objects als dat er in een instance zit, dit kunnen we misschien optimaliseren.

"Impl" directory
	• Hadden we al even besproken - dit fysieke onderscheid tussen interfaces en implementaties doen we in de SDK nergens. We zouden het ook gewoon "Assertions" kunnen noemen toch?  (de namespace is onveranderd).
	
AnyAssertion
	• "// += ResultAssertion.CreateFailure(new IssueAssertion(Issue.TODO, "TODO", "Any did not succeed"));"  ja, is een trace is hier handig?  Moeten we iets van een tracelevel opzetten in ValidationContext?

FhirPathAssertion
	• De code om de Fhir extensies op FhirPath te installeren is overgekopieerd van de SDK. Kunnen we dat voorkomen door dingen naar common te halen?

MinMaxValue
	• Ik zie het toevallig hier maar al die Assertions.EMPTY + (single assertion), dat moet sneller kunnen, anders maken we een nieuwe constructor op Assertions (of een factory method). Dit is wat zonde van de cycles.

PathSelectorAssertion
	• Waar dient deze voor ook al weer?

SliceAssertion
	• De code (die ik zelf heb geschreven) is wat verwarrend, omdat de "open" slice hier de default slice wordt genoemd. Maar dat is niet meer waar, vanaf R4 is er ook eventueel echt een @default slice - een open slice MET constraints erop (en die slice heet @default geloof ik). Tijd om dat eens in te bouwen.
	
XmlOrder.cs
	• Is niet af ;-)
	
Hoofdpunten:
	• "ValidationState" doorpassen van vader naar kind.
	• Het concept "Scheduler", blokjes mogen niet zelf Validate() op een kind aanroepen (maar pas op: slice.Condition is eigenlijk geen validatie maar een if).

	




Nieuw:
	• Backbones als sub-schema?  Backbones waarnaar gerefereerd wordt (lees: contentReference) als sub-schema?  Wat met backbones + contentReference + local constraints?
	• Hoe includeren we de geneste Definition schema's tijdens het resolven?
	• MaxLength: if this is expressed on a value that is not a string (this can happen when this assertion is expressed for a value[x] for example, the outcome should be success, just like when you specify a binding and the instance is not bindeable.
	• Waarom bij minmax met een mode werken?  Een nullable min (null = geen ondergrens) en nullable max (null = geen bovengrens) voelt voor mij logischer.
	• Wel of niet "Assertion" achter de klassenaam?
	• Ik denk dat de Exists discriminator niet werkt (ik geloof dat er een slice voor WEL en NIET bestaan moet zijn)
	• We moeten de Profile discriminator nog afmaken.
	• PathSelectorAssertion: we kunnen het statement compileren en cachen.
	• SliceAssertion: volgens mij valideren we niet meer tegen de intro slice? (deze regel: https://github.com/FirelyTeam/firely-net-sdk/blob/develop-stu3/src/Hl7.Fhir.Specification/Validation/Slicing/SliceGroupBucket.cs#L63)  - Ja, ik denk het wel, een niveau hoger…
	• In de oude validator worden de slices gerund, zelfs als het hoofdelement er helemaal niet is. Zie: https://simplifier.net/touchstonedemoproject/patient01-noextensions/$validate. Oftewel, de min cardinality wordt ge-enforced van slices, ook als er geen instance is.  Voor max geldt dat ook.
	• => We zouden de group validatables ook op de lege set elementen moeten runnen.  (misschien doen we dat al, anders werkt cardinality ook niet).
	• Slice entry: All(sliceEntry,sliceassertion)
	• Profile slicing + no discriminator slicing niet geimplementeerd
	• CardinalityAssertion: die Location klopt inderdaad niet, het is het pad in de ElementDef dat je daar encodeert, niet het pad in de instance.
	• TypeLabel -> meteen als eerste in het schema van een core datatype (of profile -> data type waarop profile gebaseerd is)
	• ReferenceAssertion -> SchemaReference(Assertion) -> fixedUrl / dynamicUrl.  Dus SchemaReference("url") in een extension.
	• Make ElementSchema implement IElementSchemaResolver so it can find nested definitions
	• Waarom resolven we ElementSchema en niet IAssertion? 
	• Is al die Async in de validator niet eerder een burden?
	• De compiler magic in de IElementSchemaResolver for the primitves needs to be repeated in every since implementation. I think we're solving this the wrong way.
	• I don't think caching should be done implicitly in the ElementSchemaResolver. I'd prefer an explicit CachedElementSchemaResolver type solution (where the user can provide the cache, is what Christiaan would say).
	• Ja, de meldingen moeten iets met placeholders krijgen. (bijv. Ook voor ITypedElement.InstanceType)
	• "$ref": "http://hl7.org/fhir/StructureDefinition/BackboneElement" & "allow additional children" - hoe hebben we dat ook alweer gedaan?
	• Het lijkt dat een aanzienlijk deel van de validatietijd opgaat aan het manipuleren van de Assertions lijst (Union, +, constructor .ToList()) en de overhead van async, terwijl er geen langlopende acties zijn (eventueel externe resource ophalen + externe terminology service).
	• Hoe combineren we de functionaliteit die choice properties en waardes parsed en childnames matched van de TypedElementOnSourceNode en de validator?  Moeten we dat doen?  Er zitten a) duplicaten in en b) de validator kijkt nog eens dunnetjes na wat de TypedElementOnSourceNode al gedaan heeft.  Ook zitten er in de TEOSN checks die eigenlijk in de validator moeten
	• We doen evidence by een failure, maar niet bij een success…..waarom eigenlijk niet?  Dan kunnen we altijd een enkele Assertion teruggeven misschien. 
	• Namespaces Firely.[Fhir].Validation?  Make consistent.
	• FhirTypeLabel should be more like IsInstanceTypeFor from ModelInfo
	• Must also be able to resolve schemas in schemas (and hence contained structdefs in structdefs)
	• Copy over the (static, compiletime) analysis of compatibility between typeref profile and typeref.code
	• Trace levels
* Verbetering string pattern doorzetten naar compile kant nieuwe validator.




Extension+Resource SchemaREferenceAssertion toevoegen

Car file serialization test:
	• Add SchemaReferenceAssertion
	• Add ValidateInstanceAssertion
	• Remove compiler magic from schema resolver
	
