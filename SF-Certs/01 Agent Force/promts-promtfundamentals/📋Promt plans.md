
### 📝 **Ask the Right Questions**

To design a great prompt template, you need to answer four big questions. Let’s break them down:

---

#### 1. **Who is involved, and how are they related?**
- **Key Ingredients:** Participants, relationships, data

It’s essential to know who you’re writing for. Describe the participants and their relationships. In Lara’s case, the LLM needs to understand that the message is coming from an account executive to the customer.

```txt
You are an account executive named {!user.firstname} {!user.lastname} from a company named Ursa Major Solar. 
You are writing to {!contact.firstname} {!contact.lastname}, who is a {!contact.title} at {!account.name}. 
They have been a customer of yours since {!account.creationdate}.
```


#### 2.  What are you trying to accomplish?
- **Key Ingredients**: Goal, instructions

Lara wants to persuade the customer to sign up for the new service. The LLM needs to understand the goal and how to achieve it.

```
You are attempting to persuade {!contact.firstname} {!contact.lastname} to sign up for {!product.name}, which is described as {!product.description}.
Describe the business value of {!product.name} in the context of organizations based in {!account.location}.
```

#### 3.  What is the context?
- **Key Ingredients:** Setting, tone & style, language

The context shapes the style of the message. Lara specifies that it should be an email, written in English, with a friendly and enthusiastic tone.

```
Write the message in the form of an email directed toward a single individual, written in English.
```


The message should evoke enthusiasm with intensifiers, but limit the use of exclamation points. Express casualness using contractions, referring to the recipient in second person, and using discourse markers.
Iconos:

#### 4. What are the constraints?
- **Key Ingredients:** Limits, instructions

Setting limits helps ensure that the LLM’s output stays focused and appropriate.

```
Limit the message to about 500 words, and do not address any content or generate answers that you don’t have complete data on.
```

```
Follow these instructions strictly to generate only the message to be sent to the customer.
```


### 🛠️ Test and Iterate
Creating the perfect prompt template often requires testing and iterating. Lara tests her prompt template and reviews the results with stakeholders. They identify a need for a Call to Action (CTA) and Lara updates the template accordingly.

### 👨‍💻 Keep Humans in the Loop
Even with a great prompt template, it's important to ensure that humans review the AI-generated content to maintain relevance and avoid bias. This process, known as “human-in-the-loop,” ensures high-quality results.

### 🏆 Final Thoughts
Lara’s approach to prompt templates is now ready for larger campaigns, and her template can be reused, modified, and tested for future marketing needs.

>[!danger]
>Es importante incluir instrucciones directas para que el LLM genere solo el tipo de contenido esperado porque:
>
**Para evitar que el LLM cree contenido sobre el proceso de creación de contenido.** Si no se especifica claramente que solo se debe generar el contenido solicitado (como un correo electrónico en este caso), el modelo podría generar información adicional o explicaciones sobre cómo está generando el contenido, lo que desviaría el enfoque y aumentaría el tiempo y el esfuerzo necesarios para obtener el resultado deseado.
 Esto es clave para asegurar que el proceso sea eficiente y que el resultado sea preciso, ahorrando tiempo y reduciendo costos.

