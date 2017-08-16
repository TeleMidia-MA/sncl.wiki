# Gramática da linguagem em EBNF


* **Start** = {**Media** | **Port** | **Context** | **Region** | **Link**};

***

* **Letras** = "a" | "b" | "c" | ... | "z" | "A" | "B" | "C" | ... | "Z";
* **Numeros** = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
* **Simbolos** = "@" | "_" | "/" | "." | "%" | "," | "-";
* **AlphaNumeric** = **Letras** | **Numeros** | **Simbolos**;

***

* **String** = '"' **AlphaNumeric** '"';
* **Property** = **AlphaNumeric** "=" **String**;
* **Refer** = "refer" "=" **AlphaNumeric**;

* **Port** = "port" **AlphaNumeric** **AlphaNumeric**;

***

* **Region** = **RegionId** {**Region** | **Property**} "end";
* **RegionId** = "region" **AlphaNumeric**;

***

* **Media** = **MediaId** {**Area** | **Refer** | **Property**} "end";
* **MediaId** = "media" **AlphaNumeric**;

***

* **Area** = **AreaId** {**Property**} "end";
* **AreaId** = "area" **AlphaNumeric**;

***

* **Context** = **ContextId** {**Port** | **Property** | **Media** | **Context** | **Link**} "end";
* **ContextId** = "context" **AlphaNumeric**;

***

* **Link** = {**LinkCondition**} "do" {**Action**} "end";
* **LinkCondition** = **AlphaNumeric** **AlphaNumeric** ["and"] ;
* **Action** = **ActionMedia** **ActionParam** "end";
* **ActionMedia** = **AlphaNumeric** **AlphaNumeric**;
* **ActionParam** = **AlphaNumeric** "=" **String**;
