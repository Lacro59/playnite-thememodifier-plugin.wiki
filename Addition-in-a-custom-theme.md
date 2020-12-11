In full screen application only the differents resources are available.

# Differents resources disponible with DynamicResource
| Name                       | Type                   | Default       | Description                |
| -------------------------- | ---------------------- | ------------- | -------------------------- |
| Tm_HasData                 | bool                   | false         | if have data               |
| Tm_FeaturesListCount       | int                    | 0             | count features items       |
| Tm_FeaturesList            | List FeaturesItem      | List.Empty    | [details](https://github.com/Lacro59/playnite-thememodifier-plugin/blob/268303f857a2a03eef3d0225382ea44af2480523/Services/IcoFeatures.cs#L120)|

# Code integration example with options "Custom theme integration"

## Show a element if there is data
```
<StackPanel Tag="{DynamicResource Th_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if the plugin is actived
```
<StackPanel Tag="{DynamicResource Th_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Show a element if there is data and the plugin is actived
```
<StackPanel Tag="{DynamicResource Th_HasData}">
    <StackPanel.Style>
        <Style>
            <Setter Property="Visibility" Value="Visible" />
            <Style.Triggers>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="{x:Null}">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
                <DataTrigger Binding="{Binding RelativeSource={RelativeSource Self}, Path=Tag}" Value="False">
                    <Setter Property="Visibility" Value="Collapsed" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <here your custom code or a element predefined with extension>
</StackPanel>
```

## Example to use Tm_FeaturesList            
```
<Grid>
    <ItemsControl ItemsSource="{DynamicResource Tm_FeaturesList}">
        <ItemsControl.ItemsPanel>
            <ItemsPanelTemplate>
                <UniformGrid Columns="{DynamicResource Tm_FeaturesListCount}" />
            </ItemsPanelTemplate>
        </ItemsControl.ItemsPanel>
        <ItemsControl.ItemTemplate>
            <DataTemplate>
                <StackPanel Width="40" Height="40">
                    <Image Width="38" Source="{Binding Icon}" Stretch="UniformToFill" 
                            ToolTip="{Binding Name}" Margin="0,8.3,0,0" />
                </StackPanel>
            </DataTemplate>
        </ItemsControl.ItemTemplate>
    </ItemsControl>
</Grid>
```

## Show list features
```
<StackPanel Name="PART_TmFeaturesList" With="optional" Height="optional" />
```
![](https://i.imgur.com/VeUzgNX.png)