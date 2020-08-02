ModelConfig is the most basic of all model-based types. It is also the base class of all types of models. It in of itself contains two variants.

## ModelConfig::Original
An original implementation of a ModelConfig. Generally useless when explicitly in this form, it is a unified method of representing any model data where the data is inside of the class itself.

## ModelConfig::Derived
A derived implementation of a ModelConfig. This means that the ModelConfig exists on its own with its own properties, but it's based on the properties and data of a different object. This is commonly used if two things are almost identical and one has slightly different properties - one will derive the other as to not define that data twice.