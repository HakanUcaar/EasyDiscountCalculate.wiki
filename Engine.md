Hesaplama işlemlerinin yapıldığı yer

**Akış**

![flow](https://github.com/HakanUcaar/EasyDiscountCalculate/blob/main/imgs/WorkFlow.png)

**Zincirleme Akış**

![flowChain](https://github.com/HakanUcaar/EasyDiscountCalculate/blob/main/imgs/WorkFlowChain.png)

## Validation
### AbstractDiscountRule
``` csharp
    public abstract class AbstractDiscountRule : IDiscountRule
    {
        public AbstractDiscountRule()
        {
        }

        public ValidationFailure Validate(IDiscount Context)
        {
            if (IsValid(Context))
            {
                return null;
            }

            return CreateValidationError(Context);
        }
        protected abstract bool IsValid(IDiscount Context);
        protected virtual ValidationFailure CreateValidationError(IDiscount Context)
        {
            var failure = new ValidationFailure(this.GetType().Name + " koşulu sağlanamadı");

            return failure;
        }
    }
``` 

Kullanım
``` csharp
    public class DoğumGünüKuralı : AbstractDiscountRule
    {
        private readonly Document _document;
        public DoğumGünüKuralı(Document document)
        {
            _document = document;
        }
        protected override bool IsValid(IDiscount Context)
        {
            return _document.BusinessPartner.BirthDate.Date == DateTime.Now.Date;
        }
    }
``` 


## Calculation