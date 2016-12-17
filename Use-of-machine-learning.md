## In a nutshell
Pylinac uses machine learning to classify images. This works by using "supervised" learning algorithms. Essentially, you feed information to a classifier algorithm and tell it "This is a picket fence, this is a winston-lutz image,..." and so on. If you feed it enough images it can extract information about the image that defines its uniqueness (called "training"). Then, when fed new images of a certain classification it can correctly identify the image as being a certain type even though it's never seen that specific image before (called "prediction").

## The Classifier
A classifier can be built using any number of inputs and "features"; as well, many types of classifiers exist. Some classifiers are more robust than others while some are quicker, etc. Pylinac uses a Support Vector Machine (SVM), which is fairly robust, and the resulting classifier isn't actually that big in terms of space. This allows a pylinac user to download the classifier on demand quickly. An SVM works by looking at the features between two or more datasets and fitting a line between them that maximizes the space on either side, like so:
![SVM](https://qph.ec.quoracdn.net/main-qimg-675fedee717331e478ecfcc40e2e4d38?convert_to_webp=true)

Only the features that bound the fitted line on either side are important (bolded points in above image) and are thus called "support vectors". The good news is that all other data points are superfluous, so even if we have voluminous total data points, only the points that make up the support vectors are kept/matter. Notably, an SVM will contort the feature space (pixel data for images) to maximize the space between the classifications. This means that while images may appear similar, an SVM will find the differences and maximize those differences in ways that are not straightforward (called principal component analysis). 

## Building the classifier
So pylinac uses an SVM and we kinda know how it works. How do we go from theory to practice? There are several machine learning libraries out there, but scikit-learn is one of the most popular as well as easiest to use. It allows for simple data input, training, and output. 

First, the images are classified manually. This just means all images are of known types. I.e. all the picket fence images are actually picket fence images, etc. Each image type is given a label or classification. 
