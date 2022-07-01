# Description of compareEndPoints method in NVDA textInfos objects

This method is used to find out whether the endpoint of the calling textInfo object is located before or after that of the textInfo object received as first parameter.

## Syntax:

> compareEndPoints(other, which)

### Parameters:

1. other:
	The other textInfo object whitch endpoint we want to compare with the current one.
2. which:
	A string object representing the extremities to be compared, they can be the following:
	- startToStart: To compare the start endpoint of the calling textInfo object with that of the one received as first parameter;
	- startToEnd: To compare the start endpoint of the calling textInfo object with the endpoint of the one received as first parameter;
	- endToStart: To compare the end endpoint of the calling textInfo object with the start endpoint of the one received as first parameter;
	- endToEnd: To compare the end endpoint of the calling textInfo object with the end endpoint of the one received as first parameter.


## Returns:

A positive or negative number 1.

Positive if the endpoint of the other object received as the first parameter is located before that of the calling textInfo object, or negative otherwise.

### Note:

In the case of a textInfo object using UIA TextRange, this return value is a negative or positive number representing the number of characters separating the 2 endpoints.

Positive if the endpoint of the other object received as the first parameter is located before that of the calling textInfo object, or negative otherwise.

UIA objects of type TextRange use the following implementation, the return value of which is defined in the NVDAObjects.UIA.UIATextInfo.compareEndPoints method:

> CompareEndpoints (src endpoint, other UIA TextRangeObject, target endpoint)

#### Parameters:

- src endpoint: The endpoint of the calling UIA TextPattern object (This parameter can be either UIAHandler.TextPatternRangeEndpoint_Start or UIAHandler.TextPatternRangeEndpoint_End);
- other UIA TextRange object: The UIA TextRange object with which to compare the endpoint;
- target endpoint: The endpoint of the UIA TextRange object received as second parameter (This parameter can be either UIAHandler.TextPatternRangeEndpoint_Start or UIAHandler.TextPatternRangeEndpoint_End).

## Acknowledgements

Thanks to @paulber007 and @abdel792 for their collaboration in the writing of this page.
