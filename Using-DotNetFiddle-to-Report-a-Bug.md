All reported bugs should include a link to a [DotNetFiddle](https://dotnetfiddle.net/) code snippet reproducing the issue. The code should clearly demonstrate what the issue is by reproducing it and adding comments where necessary to annotate where the code is failing and what the expectation is. One suggestion for the code snippet is to divide it into two sections:
* Arrange: in this section build the objects necessary for reproducing the bug
* Reproduce: here, reproduce the bug and add a comment about how the code is behaving vs. how you expect it to behave.

NB: The version of the C# Extras NuGet package chosen in the DotNetFiddle code snippet should be the same as the version for which you are reporting the bug.

# Example

[Here](https://dotnetfiddle.net/cGD6mE) is an example of a DotNetFiddle reproduction for this issue: https://github.com/ColmBhandal/CsharpExtras/issues/106. The code is below:

		var api = new CsharpExtrasApi();		
		//Arrange
		int[] oneDArray = new int[]{1, 2, 3, 4};
		int[,] twoDArray = oneDArray.To2DArray(ArrayOrientationClass.ArrayOrientation.ROW);
		
		//Reproduce: throws exception, but we would have expected index in bounds since we used a row orientation
		int secondElement = twoDArray[0, 1];

