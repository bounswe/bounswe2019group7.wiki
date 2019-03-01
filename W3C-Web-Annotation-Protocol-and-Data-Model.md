![](file:///C:/Users/lenovo/Documents/Events.png)### What is Annotation?

Annotation is a way to create associations between distinct pieces of information. Annotations are generally used to convey information about a resource or associations between resources. In traditional sense, it is a common practice among readers to highlight important sections of a text or to write comments in the margins of a book. These kind of annotations allows readers to express their opinions. In the context of the Web, a simple example of such an annotation would include a comment or a tag on a single web page, image or a blog post about a news article.

![](https://daks2k3a4ib2z.cloudfront.net/583347ca8f6c7ee058111b55/583347ca8f6c7ee058112496_Annotator-commenting-JS.png)


### About W3C Web Annotation Protocol

Currently, most of popular websites or applications use different forms of annotations. For example, Twitter uses tagging and Facebook uses comments. PDF format allow users to highlight or add comment to existing texts. The problem with these examples is that they are not shareable. W3C Web Annotation Data Model and Protocol defines a framework to design shareable and expressive annotations to solve this problem.
The Web Annotation Protocol gives a structured way of the transport mechanisms for formatting and managing annotations so that they are compatible with the Web Architecture. Web Annotation Protocol can be described simply as an HTTP API for publishing and distributing Web Annotation. The main purpose of this protocol is to define a standard that enables annotation clients and servers to operate smoothly. By being able to know this standardization and how to interact with it,  annotations can be stored in any compatible system without being locked in a single remote system. 

### About W3C Web Annotation Data Model

Objective of the Web Annotation Data Model is to bring a general form to annotations in consistent with Web Annotation Protocol so that they can be interoperable. This model offers a data model, vocabulary, specification to organize and share annotations across different hardware and software platforms. An annotation in a digital content is a Web Resource. Typcically, it is a directed graph that creates associations among resources. Annotation has a Body field, which is a descriptive resource about the target and a single Target that the Body is somehow related to. Also annotation can have other properties such as motivation when annotating a target, creator,creation time of annotation etc.
The specification of the model provides a specific JSON format for ease of creation and consumption of annotations based on the conceptual model that accommodates use cases.

![](https://w3c.github.io/web-annotation/serialization-html-note/images/intro_model.png)

## Simple Use Cases of Web Annotation Data Model

**Example** **1:** A Simple Page Annotation Model

**Annotation:**
```
{
  **"@context":** "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```

**Example** **2:** Mehmet wants to comment about a car picture that he found on internet

**Annotation:**
```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  “motivation”: “Commenting”,
  “creator” :{
      “id”: http://example.com/users/147 ,
      “type”: “Person”,
      “name”: “Mehmet” ,
      “nickname” : “Mehmet123456” ,
},
 “created”: “2019-02-24T21:00:00Z”
  "body":{
     “value”: “I love this car. “,
     “type”: “TextualBody”
},
 "http://example.com/post1",
  "target": {
     “id”: http://example.com/page1/x86knw4.jpg
     “type”:  “Image
  }
}
```
**Example** **3:** Select a rectangular region of an image

**Annotation:**
```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno4",
  "type": "Annotation",
  "body": "http://example.org/description1",
  "target": {
    "id": "http://example.com/image1#xywh=100,100,300,300",
    "type": "Image",
    "format": "image/jpeg"
  }
}
```
# Resources
1. https://web.hypothes.is/blog/annotation-is-now-a-web-standard/
2. https://www.w3.org/TR/annotation-model/
3. https://devopedia.org/web-annotation
4. https://www.youtube.com/watch?v=m2cJNDs7y2Y
5. https://www.w3.org/TR/annotation-protocol/





