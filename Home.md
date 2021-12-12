# Area Layer Test

```
type AreaLayerProps = {
  innerHeight: number,
  series: {
    data: []
  }[],
  xScale: (x: number) => number,
  yScale: (x: number) => number
};

type AreaGeneratorProps = {
  data: {
    x: number
  }
}

const AreaLayer = (props: AreaLayerProps) => {
  console.log(props);
  const areaGenerator = area()
    .x(d => {console.log(d); return props.xScale(d.data.x)})
    .y0(d => Math.min(props.innerHeight, props.yScale(d.data.y - 2)))
    .y1(d => props.yScale(d.data.y + 2))
    .curve(curveMonotoneX)

  return (
    <>
      <Defs
        defs={[
          {
            id: 'pattern',
            type: 'patternLines',
            background: 'transparent',
            color: '#3daff7',
            lineWidth: 1,
            spacing: 6,
            rotation: -45,
          },
        ]}
      />
      <path
        d={areaGenerator(props.series[0].data)}
        fill="url(#pattern)"
        fillOpacity={0.6}
        stroke="#3daff7"
        strokeWidth={2}
      />
    </>
  )
}
```


```
...
layers={[
            'grid',
            'markers',
            'areas',
            AreaLayer,
            'lines',
            'slices',
            'axes',
            'points',
            'legends',
          ]}
...
```