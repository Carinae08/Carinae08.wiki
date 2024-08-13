Basic Algorithm

<details>
<summary>수학</summary>
<details>
<summary>1. 스프라그-그런디</summary>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;스프라그-그런디란?

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;```
#include <stdio.h>
#define WIDTH 1920
#define HEIGHT 1280
#define HEADER 138

unsigned char R[HEIGHT][WIDTH], G[HEIGHT][WIDTH], B[HEIGHT][WIDTH];
int main() {
	FILE *fp1 = fopen("sample.bmp", "rb");
	FILE *fp2 = fopen("08_mosaic.bmp", "wb");
	int i, j;
	for(i=0; i<HEADER; i++) {
		fputc(fgetc(fp1), fp2);
	}

	for(i=0; i<HEIGHT; i++)
		for(j=0; j<WIDTH; j++) {
			B[i][j] = fgetc(fp1);
			G[i][j] = fgetc(fp1);
			R[i][j] = fgetc(fp1);
		}

	for(i=0; i<HEIGHT; i++)
		for(j=0; j<WIDTH; j++) {
			// how to get the average of 16x16 pixels?
			// ---- Implement start!

			B[i][j]=B[i/2*2][j/2*2];
			R[i][j]=R[i/2*2][j/2*2];
			G[i][j]=G[i/2*2][j/2*2];


			// end of implementation
		}

	for(i=0; i<HEIGHT; i++)
		for(j=0; j<WIDTH; j++) {
			fputc(B[i][j], fp2);
			fputc(G[i][j], fp2);
			fputc(R[i][j], fp2);
		}
	fclose(fp1);
	fclose(fp2);
	return 0;
}


```


</details>

</details>