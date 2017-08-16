# Gramática da linguagem em EBNF


* **Start** := (\<Media> | \<Port> | \<Context> | \<Region>)
* **Letras** := [a-z][A-Z]
* **Numeros** := [0-9]
* **Simbolos** := @_/.%,-
* **AlphaNumeric** := (\<Letras> | \<Numeros> | \<Simbolos>)

* **String** := " \<AlphaNumeric> "
* **Property** := \<AlphaNumeric> = \<String>
* **Port** := port \<AlphaNumeric> \<AlphaNumeric>
* **Refer** := refer = \<AlphaNumeric>

* **Region** := \<RegionId> (\<Region> | \<Property>) end
* **RegionId** := region \<AlphaNumeric>*

* **Media** := \<MediaId> (\<Area> | \<Refer> | \<Property>) end
* **MediaId** := media \<AlphaNumeric>

* **Area** := \<AreaId> (\<Property>) end
* **AreaId** := area \<AlphaNumeric>

* **Context** := \<ContextId> (\<Port> | \<Property> | \<Media> | \<Context> | \<Link>) end
* **ContextId** := context \<AlphaNumeric>

* **Link** := \<LinkCondition> (\<Action>) end
* **LinkCondition** := \<AlphaNumeric> \<AlphaNumeric> (and | do)
* **Action** := \<ActionMedia> \<ActionParam> end
* **ActionMedia** := \<AlphaNumeric> \<AlphaNumeric>
* **ActionParam** := \<AlphaNumeric> = \<String>
