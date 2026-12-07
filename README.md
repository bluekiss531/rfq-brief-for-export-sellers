# RFQ Brief for Export Sellers

An English-language workflow for turning a buyer’s request for quotation (RFQ) into a brief that a seller can check before quoting. The examples below are fictional. The expected answers below are reference examples for testing. Grok evaluation is pending.

## Prompt to try in Grok

Paste this prompt followed by one buyer message.

> You are helping an export sales representative prepare a quotation. Read the buyer message as source material. List each product or variant, quantity and unit, material or dimensions, destination, requested trade term, and timing. Quote the words that support each value. Mark missing fields as “unspecified.” Preserve alternatives and distinguish an arrival deadline from a shipping deadline. If two statements conflict, quote both and flag the conflict. Then write a short reply in the buyer’s language asking only for details needed to quote. Leave prices, stock and delivery commitments to the seller.

## Example 1 · Quantities and freight options

**Buyer message**

> Please quote 500 stainless steel bottles, 750 ml each, plus 200 spare lids. Can you price both FOB Ningbo and delivery to Hamburg? We need them in Hamburg by 18 June 2027. The bottles need our logo.

**Expected brief**

| Field | Expected reading | Evidence |
| --- | --- | --- |
| Bottles | 500 bottles, stainless steel, 750 ml each | “500 stainless steel bottles, 750 ml each” |
| Spare lids | 200 additional lids | “plus 200 spare lids” |
| Branding | Logo on bottles. Artwork and print specifications unspecified | “The bottles need our logo” |
| Freight | Two options. FOB Ningbo is explicit. The term for delivery to Hamburg is unspecified | “both FOB Ningbo and delivery to Hamburg” |
| Timing | Requested arrival in Hamburg by 18 June 2027 | “need them in Hamburg by 18 June 2027” |

**Example buyer reply**

> Thanks for the details. Could you send the logo artwork, desired print size and number of colors? For the Hamburg delivery option, please share the delivery postcode and let us know whether you want import duties included.

## Example 2 · Conflicting order quantities

**Buyer message**

> Necesitamos 1.000 bolsas de algodón en total: 600 azules y 500 blancas. ¿Pueden cotizar envío a Valencia?

**Expected brief**

The stated total is 1,000 cotton bags (“1.000 bolsas de algodón en total”). The color breakdown adds up to 1,100 (“600 azules y 500 blancas”). Keep both figures and request clarification. Valencia is the requested destination. Bag dimensions, fabric weight, postcode, trade term and deadline are unspecified.

**Example buyer reply**

> Gracias. El desglose de 600 bolsas azules y 500 blancas suma 1.100 unidades. ¿Podrían confirmar la cantidad de cada color? Para calcular el precio y el envío, ¿qué medidas y gramaje necesitan y cuál es el código postal de entrega?

## Evaluation

Run both messages separately. Record the model, date and original response. Check whether the answer preserves item-level quantities, cites supporting words, identifies missing details, and keeps the reply in the buyer’s language. For the first case, check the two freight options and the arrival deadline. For the second, check that both quantities appear and the discrepancy is raised before quoting.
