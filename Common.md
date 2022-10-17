Sistemin genelinde kullanılan classların tanımlandığı yer
## BusinessPartner
``` charp
    public class BusinessPartner : IBusinessPartner
    {
        public string Name { get; set; }
        public string Group { get; set; }
        public DateTime BirthDate { get; set; }
    }
``` 
## Item
``` charp
    public class Item : IItem
    {
        public string Category { get; set; }
    }
```
## DocumentLine
``` charp
    public class DocumentLine : IDocumentLine
    {
        public double Discount { get; set; }
        public double Quantity { get; set; }
        public double Price { get; set; }
        public double LineTotal { get { return Price * Quantity; } }
        public Item Item { get; set; }
    }
``` 
## Document
``` charp
    public class Document : IDocument
    {
        public DateTime DocDate { get; set; } = DateTime.Now;
        public double DocTotal { get { return Lines.Sum(x => x.LineTotal); } }
        public BusinessPartner BusinessPartner { get; set; } = new BusinessPartner();
        public List<DocumentLine> Lines { get; set; } = new List<DocumentLine>();
    }
``` 