# Gramática da linguagem em EBNF

* **Letras** := [a-z][A-Z]
* **Numeros** := [0-9]
* **Simbolos** := @_/.%,-
* **AlphaNumeric** := (\<Letras> | \<Numeros> | \<Simbolos>)

* **String** := " * \<AlphaNumeric> * "
* **Property** := \<AlphaNumeric> * = * \<String>
* **Port** := port * \<AlphaNumeric> * \<AlphaNumeric>
* **Refer** := refer * = * \<AlphaNumeric>

* **Region** := \<RegionId> * (\<Region> | \<Property>)^0 * end
* **RegionId** := region * \<AlphaNumeric>*

* **Media** := \<MediaId> * (\<Area> | \<Refer> | \<Property>)^0 * end
* **MediaId** := media * \<AlphaNumeric>

* **Area** := \<AreaId> * (\<Property>)^0 * end
* **AreaId** := area * \<AlphaNumeric>

* **Context** := \<ContextId> *(\<Port> | \<Property> | \<Media> | \<Context> | \<Link>)^0 end
* **ContextId** := context * \<AlphaNumeric>

* **Link** := \<LinkCondition> (\<Action>)^0 * end
* **LinkCondition** := \<AlphaNumeric> * \<AlphaNumeric> * (and | do)
* **Action** := \<ActionMedia> * \<ActionParam> * end
* **ActionMedia** := \<AlphaNumeric> * \<AlphaNumeric>
* **ActionParam** := \<AlphaNumeric> * = * \<String>
