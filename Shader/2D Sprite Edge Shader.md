2D Sprite 描边Shader

# first way

	Shader "Custom/SpriteOutlineDefault" {
		Properties
		{
			[PerRendererData] _MainTex ("Sprite Texture", 2D) = "white" {}
			_Color ("Tint", Color) = (1,1,1,1)
			[MaterialToggle] PixelSnap ("Pixel snap", Float) = 0
		}

		SubShader
		{
			Tags
			{
				"Queue"="Transparent"
				"IgnoreProjector"="True"
				"RenderType"="Transparent"
				"PreviewType"="Plane"
				"CanUseSpriteAtlas"="True"
			}

			Cull Off
			Lighting Off
			ZWrite Off
			Fog { Mode Off }
			Blend One OneMinusSrcAlpha

			Pass
			{
				CGPROGRAM
				#pragma vertex vert
				#pragma fragment frag
				#pragma multi_compile DUMMY PIXELSNAP_ON
				#include "UnityCG.cginc"

				struct appdata_t
				{
					float4 vertex   : POSITION;
					float4 color    : COLOR;
					float2 texcoord : TEXCOORD0;
				};

				struct v2f
				{
					float4 vertex   : SV_POSITION;
					fixed4 color    : COLOR;
					half2 texcoord  : TEXCOORD0;
				};

				sampler2D _MainTex;
				fixed4 _Color;

				v2f vert(appdata_t IN)
				{
					v2f OUT;
					OUT.vertex = mul(UNITY_MATRIX_MVP, IN.vertex);
					OUT.texcoord = IN.texcoord;
					//inspector color
					OUT.color = IN.color;
					#ifdef PIXELSNAP_ON
					OUT.vertex = UnityPixelSnap (OUT.vertex);
					#endif

					return OUT;
				}



				fixed4 frag(v2f IN) : SV_Target
				{
					fixed4 c = tex2D(_MainTex, IN.texcoord);
					c.rgb*=c.a;

					if(c.a < 0.9 && c.a > 0.1)
					{
						c = fixed4(0,0,1,1);
					}

					return c;
				}
				ENDCG
			}
		}
	}

![way1](https://github.com/daaoling/daaoling.github.io/wiki/Shader/img/way1.png)

#second way

	Shader "Custom/SpriteOutlineDefault2" {

		Properties
		{
			[PerRendererData] _MainTex ("Sprite Texture", 2D) = "white" {}
			_Color ("Tint", Color) = (1,1,1,1)
			[MaterialToggle] PixelSnap ("Pixel snap", Float) = 0
		}

		SubShader
		{
			Tags
			{
				"Queue"="Transparent"
				"IgnoreProjector"="True"
				"RenderType"="Transparent"
				"PreviewType"="Plane"
				"CanUseSpriteAtlas"="True"
			}

			Cull Off
			Lighting Off
			ZWrite Off
			Fog { Mode Off }
			Blend One OneMinusSrcAlpha

			Pass
			{
				CGPROGRAM
				#pragma vertex vert
				#pragma fragment frag
				#pragma multi_compile DUMMY PIXELSNAP_ON
				#include "UnityCG.cginc"

				struct appdata_t
				{
					float4 vertex   : POSITION;
					float4 color    : COLOR;
					float2 texcoord : TEXCOORD0;
				};

				struct v2f
				{
					float4 vertex   : SV_POSITION;
					fixed4 color    : COLOR;
					half2 texcoord  : TEXCOORD0;
				};

				sampler2D _MainTex;
				fixed4 _Color;

				v2f vert(appdata_t IN)
				{
					v2f OUT;
					OUT.vertex = mul(UNITY_MATRIX_MVP, IN.vertex);
					OUT.texcoord = IN.texcoord;
					//inspector color
					OUT.color = IN.color;
					#ifdef PIXELSNAP_ON
					OUT.vertex = UnityPixelSnap (OUT.vertex);
					#endif

					return OUT;
				}



				fixed4 frag(v2f IN) : SV_Target
				{
					half4 sample1 =
					(
						tex2D(_MainTex, IN.texcoord + float2(0.01,0.0))
					  + tex2D(_MainTex, IN.texcoord + float2(-0.01,0.0))
					  + tex2D(_MainTex, IN.texcoord + float2(0.0,0.01))
					  + tex2D(_MainTex, IN.texcoord + float2(0.0,-0.01))
					);
					sample1.rgb *= sample1.a;

					if(sample1.a > 0.9)
					{
						sample1 = fixed4(1,0,0,1);
					}

					fixed4 final = sample1;

					fixed4 c = tex2D(_MainTex, IN.texcoord);
					c.rgb*=c.a;
					if(c.a > 0.9)
					{
						final = c;
					}

					return final;
				}
				ENDCG
			}
		}
	}


![way2](https://github.com/daaoling/daaoling.github.io/wiki/Shader/img/way2.png)
